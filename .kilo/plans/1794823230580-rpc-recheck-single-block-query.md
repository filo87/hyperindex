# Plan: issue #1822 - one unfiltered block read replaces N per-selection head rechecks

Scope: `packages/cli/src/evm_rpc_source/` (Rust) + `packages/envio-tests` test. RPC source only.

## Today
- `mod.rs:recheck_head_blocks` builds `(selection_index, block, reason)` list via `head_checks::blocks_to_recheck`, per selection.
- Each tuple -> `recheck_block` -> `request_logs(LogBlocks::Hash{..}, selection)` = 1 `eth_getLogs({blockHash,address,topics})` per selection per block.
- Empty block: bloom zero -> `BloomSaysNothing` for every selection -> N requests.
- Refusal fallback: `LogBlocks::RecheckByNumber`, also per selection.
- Stat: `eth_getLogs (head block recheck)` set in `logs.rs:stat_method`.

## Decisions (resolved with user)
1. Match = `BuiltLogSelection::matches_log` locally (address + topic positions), then existing `route_logs` does registration/ownership gating.
2. Collapse only when a block needs recheck for >= 2 selections. Exactly 1 -> keep today's filtered by-hash read. 0 -> nothing. Bloom-ruled-out selections excluded from the set (criterion 4).
3. By-number fallback also collapses: one unfiltered by-number read per block.

## Design

### A. `logs.rs`
- `LogBlocks` gains no new variant. Add `BlockFilter`-less path: new fn `request_block_logs(client, blocks: LogBlocks) -> Result<Vec<RawLog>, RpcError>` sending `log_filter` with empty topics + no address. `log_filter` already omits `address` when empty and trims trailing `null` topics -> pass `&[]` topics, `&[]` addresses. Hash: `{"blockHash": h, "topics": []}`. Drop empty `topics` key for unfiltered (cleaner, spec-valid either way) - keep only if mock requires it.
- No address fallback for unfiltered read. Any error returned as-is.
- Same stat method (`stat_method` unchanged) -> one stat entry per block.

### B. `evm_hypersync_source/selection.rs`
- `impl BuiltLogSelection { pub(crate) fn matches_log(&self, address: &str, topics: &[String]) -> bool }`:
  - `Listed(addrs)`: address in list, case-insensitive (provider casing vs built strings; reuse hex decode to 20 bytes, not string compare).
  - `Any(_)`: any address.
  - Each `self.topics[i]` non-empty -> log topic i present and in set (compare decoded 32 bytes / lowercase hex). Missing log topic at constrained position -> false. Positions beyond log topics, empty -> true.
- Name per CLAUDE.md: spelled out, e.g. `matches_log_address_and_topics`.
- No comments unless non-obvious (case-insensitivity).

### C. `head_checks.rs`
- New pure fn grouping: `plan_rechecks(per_selection: Vec<Vec<(u64, RecheckReason)>>) -> RecheckPlan`:
  - `RecheckPlan { filtered: Vec<(usize /*selection*/, u64, RecheckReason)>, unfiltered: Vec<(u64, Vec<usize> /*selections*/, RecheckReason)> }`.
  - Per block: count selections. `>= 2` -> `unfiltered` entry with selection indexes; `== 1` -> `filtered`.
  - Block-level reason for trace log: `BloomMatches` if any selection BloomMatches else `BloomSaysNothing`.
- Keep `blocks_to_recheck` unchanged (unit tests stay).

### D. `mod.rs`
- `recheck_head_blocks`: build plan; run `filtered` as today; run `unfiltered` via new `recheck_block_unfiltered(query, block, hash)`; all joined in one `join_all`, results through `enrich::collect_worst`.
- `recheck_block_unfiltered`: same refusal handling as `recheck_block` (answered_block_hash_read flag, unsupported -> by-number after retries with one WARN, rate limit -> `EnrichError::Rpc`, other JsonRpc/Malformed -> `BehindHead`). Extract shared refusal classification into one helper used by both, so the policy is not duplicated.
- After success: for each selection index in the entry, `logs[index].extend(found.iter().filter(|log| selection.matches_log(..)).cloned())`. `RawLog` needs `Clone` (derive).
- Unparsable `log.address`/topics in a returned log -> skip for that selection (same as server filter would not match); do not fail the page. Structural errors still surface in `route_logs`.
- Oversized unfiltered answer (result-cap / timeout / malformed): map to `EnrichError::Rpc`; page retry path already shrinks range / backs off. Decide in impl: if `is_answer_too_large`, fall back to today's per-selection filtered reads for that block (safe degrade, correctness kept). Recommended: yes, fall back.
- WARN text for by-number refusal unchanged.
- Trace log per block unchanged shape; add `"selections": n` and `"mode": "unfiltered"|"filtered"`.

### E. Completeness / protection note (criterion 7)
- Record in code doc at top of `head_checks.rs` and in PR body, not new file:
  - One request, same replica for all selections -> removes the cross-replica gap between N parallel reads (strictly equal or better than #1801).
  - Local filter cannot hide logs: only drops logs no selection asked for.
  - Still not caught: unchanged list from #1801 "Not caught".
  - Opens the door to the planned in-source completeness check (non-zero bloom + zero logs => replica lacks block) with no extra request. Out of scope here.

## Tests (reproduce first, per CLAUDE.md)
Rung 1, `packages/envio-tests/test/RpcHeadBlockChecks_test.res`, via `Scenario.make` + mock RPC:
1. New scenario `manySelectionScenario`: config with N (e.g. 6) contracts, distinct addresses, each one event, all start_block 1. Selections stay separate per contract (address-bound, one per contract) -> N selections.
2. Case "quiet chain with many selections": head blocks empty, assert `head` calls contain exactly one `getLogs block N` per empty checked block, zero per-selection duplicates. Failing today (N calls). Needs mock to record filter shape: extend `getLogs` call label to `getLogs block N unfiltered` when no `address`/`topics` in filter, else `getLogs block N filtered`. Update existing expectations that currently assert `"getLogs block 23"` accordingly (only touch labels, keep semantics).
3. Case "events equal current path": a head block holding logs for only some of the N contracts, none matched by range answer (RangeHole / LaggingReplica-then-honest) -> unfiltered read returns logs of many contracts incl. unregistered address; assert only registered contracts' events indexed, no foreign event.
4. Case "bloom rules out": block bloom excludes selection set -> no recheck at all (existing test keeps passing; add many-selection variant).
5. Case "single selection still filtered": existing 1-contract scenarios unchanged -> `getLogs block 24` filtered.
6. Case "by-number fallback collapses": `NoBlockHashReads` + many selections -> one by-number unfiltered read per block after retries, one WARN.
7. Case "lagging replica refuses unfiltered by-hash" -> `BehindHead`, retries, then success (reuse `LaggingReplica` on many-selection scenario).
8. Case "oversized unfiltered answer" (if fallback implemented): mock errors with "query returned more than 10000 results" on unfiltered by-hash -> per-selection reads used, events correct.
Rust unit tests (same single-assert style):
- `selection.rs`: `matches_log` table - listed addr hit/miss, mixed-case address, any-address, topic position set hit/miss, missing topic, trailing unconstrained.
- `head_checks.rs`: `plan_rechecks` - 0/1/>=2 selections per block, reason merge.
- `logs.rs`: `log_filter` unfiltered by hash + by number shape.

## Steps
1. Write failing test #2 (and mock label change). Run, watch fail.
2. Add `matches_log` + unit tests.
3. Add `plan_rechecks` + unit tests.
4. Add unfiltered request fn + filter shape test; derive `Clone` on `RawLog`.
5. Wire `recheck_head_blocks` / `recheck_block_unfiltered`, shared refusal helper.
6. Tests #3-#8, make all green.
7. Update module doc in `head_checks.rs` (point E).

## Validation
- `cargo test -p envio evm_rpc_source evm_hypersync_source::selection` (exact crate name from `packages/cli/Cargo.toml`).
- `SVM_TARGET_PLATFORM=linux-amd64 cargo build --lib`, stage addon into `node_modules/envio-linux-x64` (see CLAUDE.md).
- `cd packages/envio-tests && pnpm rescript && pnpm vitest run RpcHeadBlockChecks`
- `cd packages/envio-tests && pnpm lint`
- `cargo clippy` for touched crate (Clock rule: no direct time use added).

## Risks
- Unfiltered answer size: Ethereum busy block up to hundreds of KB (#1801 measured 84-880 KB). Mitigated by >=2-selection gate and too-large fallback. Gate threshold of 2 is a guess; single constant if tuning needed.
- Duplicate logs across selections: kept per selection on purpose; `read_page` dedupes by `(block, logIndex, registration)`.
- Provider returns logs for other `blockHash` (lagging/branch): still caught by page block-store hash check, same as today.
- Mock label change touches existing assertions: keep diff to label text only.

## Unresolved questions
1. Threshold: collapse at >= 2 selections or only when many (e.g. >= 4)? Plan assumes 2.
2. Too-large unfiltered answer: fall back to per-selection filtered reads (plan) or surface as retry error?
3. Address-free selections (`Emitters::Any`) where logs of wildcard registrations make unfiltered block huge: same path, or exclude from collapse?
4. Where to put the #1801 effect note: module doc + PR body only (plan), or also a docs page?

Finish by running the tests listed under Validation.
