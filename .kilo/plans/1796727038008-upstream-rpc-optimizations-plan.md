# Plan: sync fork with upstream and port remaining RPC optimizations

## Decisions

- Base for all work: fresh `enviodev/hyperindex` `main`, not old fork code.
- Preserve current fork `main` at `2216b893b9fa49c26c8f383796856a534a59f060` before update.
- Make fork `main` and `origin/main` exactly match upstream `main` with no merge commit.
- Include general historical range merging, shared unfiltered head rechecks, and a configurable height-request floor.
- Use two focused PR branches, both based on the same upstream `main`:
  - `filo/rpc-shared-log-reads`: range merging and shared rechecks.
  - `filo/rpc-height-request-interval`: height-request floor.
- New height setting: `min_height_request_interval`; environment override `ENVIO_RPC_MIN_HEIGHT_REQUEST_INTERVAL`.
- Default height floor: `0` ms. Preserve current upstream freshness unless user opts in.
- New RPC switch: `ENVIO_RPC_MERGED_LOG_READS`, default `true`.
- Switch disables only new backfill merging and shared unfiltered rechecks. Existing upstream head folding remains active when switch is `false`.
- Shared unfiltered recheck stays only when a scenario proves fewer recheck requests without excess response data or event loss.
- Do not port bloom changes, per-recheck filter caches, or head selection folding. Upstream already has equal or broader versions.
- No legacy alias for old `min_polling_interval`. No storage migration needed.

## 1. Preserve and sync fork

1. Check clean tracked tree. Existing untracked `.kilo/` contains plans; leave untouched.
2. Fetch `upstream/main` and `origin/main` immediately before mutations. Resolve new upstream SHA.
3. Verify old fork HEAD still equals `2216b893b` and `origin/main` still equals expected SHA.
4. Create backup branch `backup/fork-main-before-upstream-2026-12-08` at old HEAD. Push it to `origin` without force.
5. Update local `main` with `git reset --hard upstream/main`; push to `origin/main` using `--force-with-lease=refs/heads/main:<expected-old-origin-sha>`.
6. Verify local `main`, `origin/main`, and `upstream/main` resolve to same SHA. Confirm backup branch still resolves to `2216b893b`.
7. Create both feature branches from synced `main`; use a separate clean worktree for each branch to prevent cross-PR contamination.

Implementation agent must obtain explicit confirmation immediately before each reset, push, commit, or PR creation as required by session instructions.

## 2. PR A: shared RPC log reads

### 2.1 General range merging

Reuse fork algorithm as behavioral reference, not as a direct cherry-pick. Upstream paths changed substantially.

Affected upstream code:

- `packages/cli/src/chain_buffer/selection/evm.rs`
  - Keep existing `Emitters::Folded` and `fold_listed_selections` for head reads.
  - Add a separate range-read representation/planner if extending `Emitters` would mix head and backfill policies.
  - Group only non-empty `Emitters::Listed` selections.
  - Group when topic0 is constrained in all or none and normalized topic1..3 values are equal. Ignore trailing empty topic positions.
  - Leave `Emitters::Any` and existing `Emitters::Folded` outside new groups.
  - Merge address union and topic0 union. Preserve equal topic1..3 constraints.
  - Deduplicate addresses by decoded bytes with `HashSet`; retain first-seen request order.
  - Split groups at `max_addresses_per_request`. Count distinct addresses, not pre-dedup lengths. Avoid an over-cap single selection: leave it on its own, matching existing own-read behavior.
- `packages/cli/src/sources/evm_rpc/mod.rs`
  - Apply new planner when `!params.is_head_fetching`; preserve upstream `fold_listed_selections` path at head.
  - Route one merged answer through existing per-request `LogsAnswer` semantics. Do not recreate old fork's cloned per-selection vector model if it would weaken request provenance.
  - Preserve head checks, bloom evidence, typed `SourceFailure`, rate-limit behavior, request metrics, and chain-wide registration matching.
- `packages/cli/src/sources/evm_rpc/logs.rs`
  - Extend current fallback path. Keep `Retry-After`, `RateLimited`, and transport errors unchanged.
  - Multi-block result-cap/response-size errors return to `retry_result` for range narrowing.
  - One-block result cap, timeout, or malformed response reads original parts separately.
  - Explicit filter-size refusal reads original parts separately and disables new merging for that source after successful fallback.
  - Preserve upstream per-answer selection metadata after split; one replica's response must not suppress another response's head recheck.
- `packages/cli/src/sources/evm_rpc/classify.rs`
  - Reuse existing classifiers where possible. Add narrow filter-size detection only if current messages cannot distinguish it from caps, throttling, and range limits.

Default source behavior on repeated unknown one-block refusals: after three successful split fallbacks, disable new merging for that source and emit one warning. Do not change existing head-fold fallback policy.

### 2.2 Shared unfiltered head rechecks

Affected upstream code:

- `packages/cli/src/sources/evm_rpc/head_checks.rs`
  - Add pure recheck planner grouped by block after existing per-answer `blocks_to_recheck` results.
  - Keep one selection's recheck filtered.
  - For two or more distinct requested answers for same block, plan one unfiltered read by block hash.
  - If upstream folding already produced one response for the block, do not replace it with unfiltered read.
- `packages/cli/src/sources/evm_rpc/mod.rs` and `logs.rs`
  - Execute unfiltered read with no address/topic keys.
  - Route returned logs through existing chain-wide matcher once; preserve duplicate removal by `(blockNumber, logIndex)` and log/block hash checks.
  - Associate shared answer with every participating answer for head-check purposes only after successful complete response.
  - On response-cap, timeout, malformed response, or known unsupported unfiltered request, retry each participating original selection through existing `request_logs` path.
  - Preserve EIP-234 lagging-node behavior. A missing block hash or unknown-block refusal must remain `BehindHead`, not silently become an empty by-number answer.
  - Do not change upstream `ChainBlooms` or `answered_block_hash_read` safeguards.

Acceptance gate: demonstrate a case that upstream handles with at least two rechecks and new code handles with one. Assert exact events and response size. If no such case exists after current head folding, or unfiltered response proves excessive, omit this subfeature from PR and report evidence instead.

### 2.3 PR A switch

Follow current environment architecture:

- `packages/cli/src/indexer_env.rs`: add optional `merged_log_reads` to `RpcSyncEnv`; parse `ENVIO_RPC_MERGED_LOG_READS` using existing boolean reader, default `true`.
- `packages/envio/src/IndexerEnv.res`: mirror field.
- `packages/envio/src/sources/ChainSources.res` / `Source.res` and `packages/cli/src/sources/source.rs` as needed: carry resolved switch into `EvmRpcClientConfig`.
- `packages/cli/src/sources/evm_rpc/mod.rs`: switch gates only the two new behaviors.
- No YAML option for this switch. No generated public TypeScript API change unless current binding generation requires it.

### 2.4 PR A tests first

Add failing reproductions before implementation. Follow current paths and test style, with one assert on whole expected value.

- Rust planner tests in selected module:
  - Same normalized topic1..3 merges; different filters stay separate.
  - Address-free, existing folded, unconstrained-topic0 combinations stay safe.
  - Decoded address aliases dedupe; deterministic ordering and address caps hold.
- New `packages/envio-tests/test/sources/RpcMergedRangeReads_test.res`, modeled on current `RpcFoldedLogsQuery_test.res` and `RpcHeadBlockChecks_test.res`:
  - Multiple configured contracts on a multi-block historical page produce one `eth_getLogs` instead of one per selection.
  - Cross-product logs route only to correct handlers, exactly once.
  - Address-free selections remain separate.
  - Filter-size refusal splits and becomes sticky after successful fallback.
  - Multi-block caps narrow range; one-block cap/timeout/malformed response splits.
  - Rate limit preserves range and does not split.
  - Split responses from uneven replicas still trigger correct per-answer rechecks.
- Extend `RpcHeadBlockChecks_test.res` or add focused source scenario:
  - Two actual answers missing same block produce one unfiltered by-hash request.
  - Single folded answer does not gain an unfiltered request.
  - Unfiltered refusal falls back to original filtered reads with no missing/duplicate events.
  - Missing/unknown hash remains failover behavior.
- Environment tests in `indexer_env.rs`: default true, explicit false, invalid value rejected.

Run targeted Rust tests, then rebuild native addon with documented commands. Run targeted ReScript tests for merged reads, folded logs, head checks, source retry, rate limits, rollback, and metrics. Run `pnpm lint` in `packages/envio-tests`, `cargo fmt --check`, and targeted clippy. Do not run full suite locally.

## 3. PR B: height-request interval

### 3.1 Config plumbing

- `packages/cli/src/config_parsing/human_config.rs`: add optional `min_height_request_interval` beside `polling_interval`, documented as minimum start-to-start gap between height requests on one RPC source; zero disables floor.
- `public_config.rs`, `system_config.rs`, config snapshots, all-options fixture, and `packages/envio/evm.schema.json`: follow neighboring `polling_interval` plumbing.
- `packages/cli/src/indexer_env.rs`: add optional field to `RpcSyncEnv`; parse `ENVIO_RPC_MIN_HEIGHT_REQUEST_INTERVAL` with non-negative integer reader.
- `packages/envio/src/IndexerEnv.res` and `Config.res`: mirror field and apply environment-over-YAML precedence with existing `overridden` helper.
- `packages/cli/src/sources/source.rs`: add optional field to `RpcSyncOptions`, store resolved `min_height_request_interval.unwrap_or(0)` on RPC `Source`, expose napi getter. HyperSync uses `0`.
- `packages/envio/src/sources/Source.res`: add `minHeightRequestInterval: int` to source type.

### 3.2 Scheduler behavior

Modify `packages/envio/src/sources/heights/HeightFeed.res`:

- Store configured floor and last height-request start time.
- Record start immediately before every `source.getHeight()` call, including idle stream catch-up.
- Before each poll-loop request, sleep for `max(0, floor - elapsedSinceLastStart)` using feed `Clock`.
- Treat floor sleep as `Cadence`, never `Backoff`.
- On wake, recompute remaining gap; never restart full floor.
- Apply `max(normal cadence/backoff, remaining floor)` so floor never shortens retry backoff.
- Preserve current `pollsBehindStream` wake suppression from upstream #1860.
- Default zero retains immediate first poll and existing timing.

### 3.3 PR B tests first

- `packages/envio-tests/test/config/Config_test.res`: YAML parsing and environment precedence under new names; absent value gives zero; negative/invalid values rejected.
- `packages/envio-tests/test/sources/HeightPolling_test.res`, adapted to current upstream mock source:
  - Zero floor preserves immediate poll.
  - New waiter cannot trigger request before floor expires.
  - Longer normal cadence remains unchanged.
  - Longer retry backoff remains unchanged.
  - Wake during floor recomputes remainder.
  - Held-source recovery polls do not multiply on stream pushes.
- `packages/envio-tests/test/sources/RpcRealtimePolling_test.res`: real local RPC requests respect configured floor.
- Rust environment/config tests assert full parsed value, not field-by-field assertions.

Rebuild native addon, run only relevant config/polling/source tests, `pnpm lint`, `cargo fmt --check`, and targeted clippy.

## 4. PR preparation

- Keep each branch limited to its own commits and generated artifacts required by existing checks.
- Inspect `git status`, complete diff, and recent log before commit. No secrets, plans, benchmark captures, or local build artifacts in commits.
- PR A description: problem, difference from #1907, exact grouping/fallback semantics, opt-out, measured request counts, response-size tradeoff, correctness tests. Reference closed #1840 as earlier implementation and #1907 as base design without claiming prior review approval.
- PR B description: why `polling_interval` alone is insufficient, start-to-start semantics, zero default, YAML/environment precedence, measured results from `.kilo/plans/1794904850594-rpc-merged-range-reads-ab-report.md` clearly labeled as old-fork measurements, and current tests.
- Repository has no pull request template at `.github/PULL_REQUEST_TEMPLATE`; use concise `Why`, `What changes`, `Behavior`, `Verification` sections consistent with #1907.
- Show exact final titles and bodies for consent immediately before PR creation. Do not publish without all-caps consent.
- Open PRs as drafts until current upstream CI/checks and local review are clean, unless user requests otherwise.

## Final validation gate

1. Confirm synced main SHA still matches upstream; if upstream moved, rebase both feature branches before PR and rerun targeted tests.
2. Confirm backup ref and old commit remain retrievable from `origin`.
3. Confirm PR A contains no polling changes and PR B contains no range/recheck changes.
4. Run each PR's targeted tests after native addon rebuild.
5. Review final diffs against closest upstream neighbors for naming, comments, error taxonomy, virtual-time use, and single whole-value assertions.

## Resolved questions

- Scope: all three fork-only concepts; shared recheck subject to measured-benefit gate.
- Sync: backup old main to origin, then exact upstream parity.
- PR structure: two independent PRs.
- Merge switch: environment opt-out, default enabled; does not disable existing head folding.
- Height name: `min_height_request_interval` / `ENVIO_RPC_MIN_HEIGHT_REQUEST_INTERVAL`.
- Height default: `0` ms, opt-in.
