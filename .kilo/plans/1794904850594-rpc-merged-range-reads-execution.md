# RPC freshness and cost: execution plan

This plan replaces the earlier execution plan after review findings B1 and B2. It covers poll spacing (F2) and measurement for header reuse (F1). The [merged range read spec](1794909413832-rpc-merged-range-reads-spec.md) supplies the baseline.

**Release boundary.** Implement F2 first. For F1, measure possible savings without reuse. Do not ship a header cache or its configuration in this release. The earlier approval for default-on reuse remains a preference for a safe future design, not approval to ship the unverified cache. No WebSocket work, proxy changes, partition changes, or cluster writes.

## Status (2026-11-27)

**F2 is shipped to the fork and measured.** Commit `2216b893b` on `origin/main` (`filo87/hyperindex`). It holds the YAML key, both environment overrides, the `HeightFeed` floor, the tests, the schema, and the review fix: `min_polling_interval` above `2147483647` fails at YAML parse with a message that names the key. `polling_interval` was not bounded, per section 1.

**Checks passed:** Rust schema and codegen tests, clippy, rustfmt on the edited file, input lint, and 97 targeted ReScript tests.

**F1 is not started.** No header cache and no observer exist. The A/B data below changes the case for F1. See section 3.

**A/B result.** The local `cfg-api-v4` testnet indexer ran two 300 s windows at the head on four chains (`11155111`, `421614`, `84532`, `998`). Heads come from HTTP polling and the RPC. Only the floor changed. Full report: `1794904850594-rpc-merged-range-reads-ab-report.md`.

| Metric over 300 s | A, floor `0` | B, floor `2000` | Change |
| --- | ---: | ---: | ---: |
| `eth_blockNumber` | 1826 (6.09/s) | 599 (2.00/s) | -67% |
| `eth_getBlockByNumber` | 3647 | 2813 | -23% |
| `eth_getLogs` | 2191 | 1091 | -50% |
| `eth_getLogs (head block recheck)` | 6 | 12 | +6 |
| All RPC requests | 7670 (25.6/s) | 4515 (15.1/s) | -41% |
| Blocks processed | 2787 | 2761 | -1% |

Every chain stayed at the head in both windows. Block progress equals RPC known height within 6 blocks.

**Findings that change this plan:**

1. **The floor works as designed.** Each chain held exactly `0.50/s` in B, one poll per `2000` ms.
2. **Sources.** In realtime the `for: realtime` RPC is Primary and HyperSync is Secondary (`SourceManager.res:316-323`, `:818`, `:907`). All four chains took their heads from the RPC after sync. HyperSync `getHeight` stopped.
3. **Corrected advice on the floor value.** An earlier note said a floor of `750` or `1000` changes nothing at the default `1000` ms cadence. That is true only for a chain that polls at or below `1/s`. In A, three chains polled above `1/s` (`84532` at `2.30/s`, `998` at `1.45/s`, `421614` at `1.29/s`), because a new wait cuts the cadence sleep and polls at once. A floor `F` caps each chain at about `1/F`. Prediction, not measured: floor `1000` gives about `4.0/s` in total, and floor `750` about `5.0/s`. The `2000` result fits the same model.
4. **Traffic mix in A.** Header reads (`eth_getBlockByNumber`) were 47.6%, page reads (`eth_getLogs`) 28.6%, height polls 23.8%, head rechecks 0.1%. Height polls are the smaller share. The floor's direct saving is the height share only.
5. **Header reads per processed block.** A: `1.31`. B: `1.02`. Each page reads every checked block by number, so about `1.0` per block is the floor at the head (`head_checks.rs:50`, `enrich.rs:507`). A had about `860` repeat header reads in 300 s. B had about `52`. The floor removed about 94% of the repeats here.
6. **Page reads fell too.** `eth_getLogs` per block fell from `0.79` to `0.40`. The probable cause is slower head detection, so one page covers several blocks. Workload variance is not excluded. The largest change is `84532` (`1479` to `450`).
7. **Freshness cost.** The floor adds up to its own value to head detection. At `2000` ms that is up to 2 s. No latency series could be compared, because the restart reset the counters and `envio_progress_latency` was absent at the head.

**Limits.** One run for each setting, 300 s each. Window A began about three minutes after the chains reached the head. The page-read drop is not isolated.

## 1. Poll settings

| Per-RPC YAML key | Fleet environment override | Default | Effect |
| --- | --- | ---: | --- |
| `polling_interval` | `ENVIO_RPC_POLLING_INTERVAL` | `1000` ms | Existing delay after a successful poll while the wait stays open. This release adds the environment override. |
| `min_polling_interval` | `ENVIO_RPC_MIN_POLLING_INTERVAL` | `0` ms | Minimum gap before the source's next poll-loop request. `0` keeps the immediate poll for a new wait. |

Environment overrides YAML. YAML overrides the default. Remove the fleet override before you tune individual RPC sources in YAML. Reject negative values for the new key and invalid values for the new environment settings. Limit the new values to integers that fit the runtime timer range. Do not change existing YAML behavior for `polling_interval`.

- **Freshness first:** leave `min_polling_interval` at `0`. Reduce `polling_interval` on selected chains if the delay inside an open wait is too long.
- **Fewer requests:** start with `min_polling_interval: 1000` on selected chains. Try `2000` if the event latency allows it. Leave `polling_interval` at `1000` for the first comparison. A floor `F` caps a source at about `1/F` polls per second. It does not slow a source that already polls slower than that. Measured on four testnets: `2000` cut height polls by 67% and all RPC requests by 41% (see Status).
- A `1000` ms floor permits at most one poll-loop request per second per source in steady state. With 15 HTTP feeds, 15/s is an illustrative ceiling, not a forecast. The old fleet sample had 22.8/s. The actual difference depends on source count and wait cadence. The gate can add up to one configured minimum interval to a poll that would start immediately. It does not set an end-to-end freshness limit.

## 2. Implement F2

1. **Reproduce first.** Use the local JSON-RPC scenario in `packages/envio-tests/test/RpcRealtimePolling_test.res` as the model. Use real YAML, schema, and handlers. Add a case with `polling_interval: 10` and `min_polling_interval: 300`. Record request arrivals at the HTTP server. Confirm the YAML fails with the old parser. After wiring the setting, confirm the request spacing case fails without the gate. Use a wide tolerance for the real I/O test. Check the exact boundary on virtual time.
2. **Wire the setting.** Add the optional `min_polling_interval` field to `human_config.rs`, the URL shorthand in `system_config.rs`, and both `RpcConfig` sites in `public_config.rs`. In `Config.res`, update `rpcConfigSchema`, both sync config types, `hasSyncConfig`, and the options record. Cover a YAML RPC with only the new field so a missed `hasSyncConfig` check cannot hide behind another option. Resolve both environment overrides in `Env.res` and `EvmChain.getSyncConfig`. Set optional `Source.t.minPollingInterval` in `RpcSource.res`. Other source types leave it absent. No N-API change.
3. **Enforce the floor.** In `HeightFeed.res`, record the request start with `feed.clock.now()` in `heightWithin` when the floor is active. In `runPollLoop`, use the existing cadence sleep for the remaining gap, rounded up. After each wake, check `shouldPoll` and recompute the gap before any request. Do not add an await when the floor is off or no delay is due. The first request needs no delay. No stream push resets the request timestamp.
4. **Preserve recovery behavior.** The floor applies to every poll-loop waiter on that source, including a waiter after rollback. The shortest waiter cadence still sets the normal delay, but it cannot bypass the floor. The floor can extend a retry gap, but cannot shorten the current backoff, stalled cadence, or reduced cadence. An idle reconnect catch-up bypasses the floor and sets the last request start, so the next poll-loop request respects it. Startup height requests outside `HeightFeed` do not use the floor. Put these exceptions in the schema description. Do not change stream behavior.
5. **Pin the timing.** Extend `HeightPolling_test.res` and the optional mock source settings. With a `1000` ms floor, finish a page after a poll and expect no new poll at `999` ms. Expect one at `1000` ms. Add cases for a wake before the deadline, a poll already due, and a longer normal cadence or backoff. Keep the existing immediate-poll test unchanged. Use `expectNewHeightCalls`, `Scenario.resolveInitialHeight`, and the scenario clock. Use one assertion on the whole result when a test checks several values.
6. **Check the configuration.** Extend the all-options YAML fixture and its snapshot. Regenerate the schema with `SVM_TARGET_PLATFORM=linux-amd64 make -C packages/cli update-schemas`. Keep only intended changes. Test default, YAML, valid environment override, and invalid environment values with a controlled environment before module load. Do not change `process.env` after `Env.res` loads or assert defaults against the developer's ambient environment.

## 3. Measure F1 before a build

The 4.8 headers/s figure is an estimate of excess traffic from aggregate counters, not a count of cache hits. The excess can include retries, enrichment, and rollback requests. `Inflight` already shares concurrent requests. A repeat must start after the original response completes and before reuse expires.

**New evidence from the A/B run (see Status).** At floor `0`, header reads ran at `1.31` per processed block, about `2.9/s` of repeats across four chains. At floor `2000`, they ran at `1.02` per block, about `0.17/s`. Head rechecks were `6` and `12` per 300 s. So in this deployment the floor removes most repeat header reads, and the head-recheck path that section 4 protects carries almost no traffic. A header cache would add its risk for a saving that F2 already captures here.

**Recommendation: defer F1.** Do not build the observer unless one of these holds: a target workload cannot accept a floor of `1000` or more, a target has many partitions on one source with repeats still above about `5%` of header reads at the chosen floor, or the repeat gain in B does not repeat. The repeat of B (section 5) is the gate. If the gate fails, run the measurement below.

1. **Count potential hits without reuse.** On a representative two-partition workload, start with chain `143` or `42161`. Use existing RPC traces if they contain the required data. Otherwise, add a temporary observer in a local build only. Record source identity, partition ID, block number, checked range, retry, start and completion times, and request purpose. Distinguish actual HTTP requests from `Inflight` joins. Separate retries, rollback searches, and field enrichment. Do not record endpoint credentials or response bodies.
2. **Estimate safe savings.** Use at least five minutes at the head. Report repeat gaps and eligible savings for `250`, `500`, `1000`, and `2000` ms. Count only success from a different partition on the same source. Exclude single-block pages, fresh anchors, retries, and requests already shared by `Inflight`. Deduct any extra anchor calls that would replace an in-flight join. Report net requests/s. If no representative trace is available, stop F1 after the local reproduction and report the limit. Do not infer capture from the 4.8/s estimate.
3. **Compare alternatives.** F1 can reduce actual RPC calls if the trace shows a useful net saving. F7 can reduce HTTP traffic without a cache, but does not reduce per-method Compute Units when the provider bills each batch item. F8 can reduce upstream duplicate calls, but a proxy cache for unfinalized blocks has the same stale-header risk. Neither alternative is in this release.

## 4. Safety gate for a future F1 plan

`head_checks.rs:149-185` can skip a recheck on a trusted zero bloom or a nonmatching bloom. An empty range result has no log hash to expose a fork. A short TTL and `on_reorg` clear cannot close this gap. A matching-only bloom rule cannot prove the cached hash is current either.

- **Candidate to measure, not to ship:** reuse only a contiguous prefix of checked headers that links to a fresh suffix in the same page. Always make a new request for the last checked header when reuse would occur. Before any bloom decision, validate block numbers, hashes, and every parent link from the reused prefix through that fresh anchor. This checks agreement with a fresh RPC response, not consensus across replicas. If a header is absent, invalid, or on a different branch, discard the reused headers and use the existing fresh-read path. The fresh path must keep its current error and recheck rules. A one-block page has no reusable prefix.
- **Recheck rule:** a reused header may drive a bloom skip or a by-hash recheck only after the page verifies its hash against that chain of parent links. This replaces the old restriction on recheck candidates, which did not guard bloom skips. Do not use a cached bloom before validation.
- **Cache limits for a later plan:** per RPC client, only across sibling partitions. Keep only valid successful headers. No reuse on retry or rollback searches. On reorg or source inconsistency, clear the cache and advance a generation so old requests cannot refill it. Expiry uses the source clock, not `Instant::now()` in the RPC path. Set the window from the measured repeat gaps.
- **Required red cases before a cache build:** start at the User API with YAML, real handlers, and a local RPC server. Make sibling reads sequential. Change an interior block after the first partition sees a zero or nonmatching bloom. Give the second partition an empty range result and a fresh anchor from the new branch. Verify a fresh read and recheck recover the expected event. Also cover a single-block page, invalid links, and a request that completes after invalidation. If the outside reproduction cannot demonstrate the defect or the savings, report that result before any cache work.
- **Ship decision:** choose whether to pursue F1 only after the measurement and safety cases. Revisit the `2000` ms default then. Until that decision, fresh checked headers and existing in-flight sharing remain the default.

## 5. Validation and rollout

No migration. With both new environment settings unset and no new YAML key, verify the old poll behavior. Keep the first test deployment at those defaults. Any deploy or configuration change requires separate consent.

Runs A (`0`) and B (`2000`) are done. See Status. Remaining runs use the same `cfg-api-v4` testnet setup: set `ENVIO_RPC_MIN_POLLING_INTERVAL` in `../cfg/cfg-api-v4/.env`, restart, wait about one minute at the head, hold five minutes, and read `http://localhost:9898/metrics` at both ends. Take counter deltas grouped by `chainId` and `method`. Keep `ENVIO_RPC_POLLING_INTERVAL` unset. Do not print `.env` values. The file holds RPC URLs and tokens.

1. **Run C, floor `1000`.** Tests the model in Status finding 3. Predicted: about `1.0/s` per chain and about `4.0/s` in total. A result far from that means the model is wrong, and the plan must change.
2. **Repeat B, floor `2000`.** Confirms the page-read and header-read drop. This is the gate for F1.
3. **Long run.** Hold floor `1000` or `2000` for at least 30 minutes. Compare event throughput, stalls, failover, and head freshness. Record the block timestamp lag against wall clock, because `envio_progress_latency` was absent at the head.
4. **Slow-chain check.** Measure the added detection delay on `11155111` (12 s blocks) and on a fast chain (`421614`). State the worst-case delay for each floor value.

Revert the floor to `0` if freshness or recovery regresses beyond the application's limit. Do not report request savings as Compute Unit savings without provider data. Any deploy or configuration change outside this local run requires separate consent.

**Optional follow-up, not required.** The schema description of `min_polling_interval` does not say that a floor caps a source at about `1/F` and does nothing to a slower source. Add one sentence after run C confirms the model. Regenerate the schema and rerun the schema test.

## Handover for the next agent

Start from commit `2216b893b`. Read Status first. Do not redo F2.

- **Run the checks again** from a clean tree, to prove the baseline: the commands in the final step below.
- **Analysis task.** After the user supplies runs C, the B repeat, and the long run, update the report `1794904850594-rpc-merged-range-reads-ab-report.md` with the new tables and a final verdict on the floor value and the F1 gate. The user runs the indexer. The agent reads counters and does not deploy or change configuration.
- **Code task, only if run C contradicts the model.** The floor logic is in `HeightFeed.res` (`minPollingGap`, `heightWithin`, `runPollLoop`). Read the loop, `wakeCadence`, and `syncPolling` before any change. Add a failing virtual-time test first.
- **F1 task, only if the gate fails.** Follow section 3, then section 4. Do not ship a cache.
- **Secrets.** `../cfg/cfg-api-v4/.env` holds RPC URLs, an API token, and database passwords. Mask values in any output.
- **Native addon.** Rebuild and stage it after any Rust change, as `CLAUDE.md` says. The local Postgres for tests ran in a Docker container named `envio-test-pg` on port 5433. Check that it still runs. Node `22.13.1` cannot run `pnpm lint`. Use `node --experimental-strip-types scripts/lint-inputs.ts`.
- **Do not format with `rescript format` over the whole tree.** It reformats unrelated files. Edit with the editor tools.

**Unresolved questions.**

1. Which floor value should the target deployment adopt: `1000` or `2000`? It depends on the freshness limit of the application. Recommended: `1000`, pending run C and the long run.
2. Is a 2 s worst-case head delay acceptable for the target consumers? No data yet.
3. Does the user want the schema description updated after run C?
4. F1 stays deferred. Confirm that the user agrees with the gate above.

**Final step: run the tests.** From the repository root, run the targeted Rust checks and rebuild the native addon. Stage it in `node_modules/envio-linux-x64` as specified in `CLAUDE.md` before the ReScript tests.

```sh
SVM_TARGET_PLATFORM=linux-amd64 cargo test --lib -p envio test_evm_config_schema
SVM_TARGET_PLATFORM=linux-amd64 cargo test --lib -p envio internal_config_json_code_with_all_options
SVM_TARGET_PLATFORM=linux-amd64 cargo test --lib -p envio min_polling_interval
SVM_TARGET_PLATFORM=linux-amd64 cargo clippy -p envio --lib
SVM_TARGET_PLATFORM=linux-amd64 cargo build --lib
```

From `packages/envio-tests`, run:

```sh
pnpm rescript
pnpm vitest run HeightPolling HeightSubscription NewBlockWait BelowHeadPollingPin UnknownHeightPolling StalledPolling RpcRealtimePolling Config_test
pnpm lint
```

On Node below `22.18`, `pnpm lint` fails to start. Run `node --experimental-strip-types scripts/lint-inputs.ts` instead. `RpcSource_test` needs `ENVIO_API_TOKEN` and is not part of this list.
