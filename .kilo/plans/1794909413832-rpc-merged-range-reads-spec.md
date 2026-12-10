# Spec: one merged eth_getLogs for the log selections of an RPC page

Status: phase 1 shipped and measured on 2026-11-18 (section 15). Decisions recorded in section 13.
Date: 2026-11-17. Last updated: 2026-11-24.
Replaces: sections 6 to 9 of `.kilo/plans/1794904468112-rpc-request-reduction-review.md`.

## 0. Terms

- **Page**: one `EvmRpcClient.get_next_page` call for one partition (`packages/cli/src/evm_rpc_source/mod.rs:606`).
- **Selection**: one `BuiltLogSelection` (`packages/cli/src/evm_hypersync_source/selection.rs:13`).
- **Listed selection**: a selection with `Emitters::Listed` and one or more addresses.
- **Address-free selection**: a selection with `Emitters::Any`.
- **Own read**: one `eth_getLogs` for one selection. The code sends this read today.
- **Read group**: the Listed selections of one page that one merged read serves.
- **Merged read**: one `eth_getLogs` with a filter that covers each selection of a read group.
- **Pick**: the local match of a merged answer to one selection with `LogMatcher` (`selection.rs:52-109`).
- **Cycle**: one page for each partition of a chain over the same new blocks.

Paths below are relative to `packages/cli/src/evm_rpc_source/` unless they show a full path.

## 1. Problem

### 1.1 Measurements

Source: pods `cfg-api-v4-main-eu-pr-20261116-01-indexer-7fd6f46687-zqjps` and `cfg-api-v4-test-eu-pr-20261116-02-indexer-8d47878bf-49js7`, sampled on 2026-11-17. The interval comes from the delta of `envio_process_metric_time_seconds`. All cluster access was read-only.

| metric | main, 61 s | main, 468 s | test, 61 s |
| --- | ---: | ---: | ---: |
| `eth_getLogs` req/s | 424.6 | 400.3 | 121.3 |
| `eth_getBlockByNumber` req/s | 37.7 | 37.4 | 13.4 |
| `eth_blockNumber` req/s | 22.4 | 21.5 | 6.2 |
| `eth_getLogs (head block recheck)` req/s | 3.8 | 3.4 | 0.07 |
| total RPC req/s | 488.4 | 462.6 | 140.9 |
| pages/s (`envio_fetching_block_range_total`) | 17.25 | n/a | 5.12 |
| blocks/s (`envio_fetching_block_range_size`) | 55.5 | n/a | 19.9 |
| events/s (`envio_progress_events`) | 11.1 | n/a | 3.5 |

The old plan reported 1192 req/s for main. Its own cumulative table gives 361 `eth_getLogs`/s. Its script divides by a fixed 60 s. Do not use the old absolute rates.

### 1.2 Root cause

- A page sends one own read for each selection (`mod.rs:1010-1027`).
- `SelectionBuilder::build` makes one Listed selection for each contract (`selection.rs:255-259`, `selection.rs:323-340`).
- `compress` folds topic0 values only inside one contract (`selection.rs:172-203`).
- Thus `eth_getLogs` per cycle equals the contract count of the chain, plus a few more selections.

| chain | partitions | contracts (`/discovery`) | `eth_getLogs` per page | per cycle |
| --- | ---: | ---: | ---: | ---: |
| 4663 | 1 | 28 | 28.0 | 28 |
| 36900 | 1 | 27 | 27.0 | 27 |
| 59144 | 1 | 29 | 30.0 | 30 |
| 196 | 2 | 41 | 21.0 | 42 |
| 1672 | 2 | 43 | 22.0 | 44 |
| 10 | 2 | 44 | 23.0 | 46 |
| 8453 | 2 | 51 | 26.5 | 53 |
| 1 | 2 | 51 | 29.0 | 58 |

- On all 15 main chains, `envio_fetching_block_range_size` divided by block production is 1.00 times the partition count. Each partition reads each new block once.
- At the head, a page holds 1 to 23 blocks (fleet mean 3.2) and almost no logs.

## 2. Goal

- G1: A page sends one `eth_getLogs` for each read group, not one for each selection.
- G2: Each selection receives the same logs that its own read returns.
- G3: A page completes in each case where the own reads of today complete.
- G4: The head checks, the rechecks, routing, and the HyperSync source do not change. Phase 2 (section 4.7) changes only the filter of a multi-selection recheck.

Non-goals: partition merge, height polls, header reuse, JSON-RPC batch. Section 12 lists them.

## 3. Decision: a merged filter, not an unfiltered read

1. **Providers that require an address.** On 2026-11-17, publicnode endpoints for BSC, Base, and Arbitrum refused an address-free `eth_getLogs` with `-32701 "Please specify an address in your request..."`. `bsc-dataseed.bnbchain.org` returned `-32005 "limit exceeded"`. `is_answer_too_large` (`logs.rs:98-104`) is false for both errors, so an unfiltered page read fails at each range width. A merged read carries addresses.
2. **Response size.** One unfiltered Ethereum block returned 717 KB (796 logs). Seven Monad blocks returned 806 KB. At 0.98 pages/s, chain 143 alone then reads about 0.8 MB/s. A merged read returns only the logs of our addresses.
3. **Small difference in cost.** An unfiltered read saves only the extra read groups of a page. On main that is about 18 req/s.
4. **eRPC.** The `cfg-api-erpc-eu-v0-5-config` config map sets `getLogsMaxAllowedRange: 10000`, `getLogsSplitOnError: true`, and `getLogsSplitConcurrency: 4`. It sets no address cap and no topic cap. Thus eRPC sends a merged read upstream as one request, unless the upstream returns an error. eRPC caches empty unfinalized `eth_getLogs` answers for 30 s, by request. Different filters do not share a cache entry.

## 4. Design

### 4.1 Read plan

Add the pure function `plan_range_reads(selections: &[BuiltLogSelection]) -> Vec<RangeRead>` in a new module `range_reads.rs`.

```rust
pub(super) enum RangeRead {
    /// One selection, read the way it is read today.
    Own(usize),
    /// Two or more Listed selections, read with one merged filter.
    Merged { selections: Vec<usize>, filter: BuiltLogSelection },
}
```

Rules:

1. An address-free selection keeps its own read and its by-address fallback (`logs.rs:161-204`).
2. Listed selections go in one read group when two conditions are true:
   - Their values at topic positions 1, 2, and 3 are equal.
   - Topic0 is constrained in all of them or in none of them.
3. A read group with one selection gets `RangeRead::Own`.
4. A read group with two or more selections gets `RangeRead::Merged`.
5. The plan keeps the order of the first selection of each group. The plan is deterministic.

Reason for rule 2: a merged filter must not remove a constraint. A `where` filter on topic1, topic2, or topic3 can reduce a high-volume event to a few logs. With `null` at that position, the read returns every log of that event from all addresses of the group.

Compare topic positions after you remove trailing empty positions. `BuiltLogSelection.topics` can hold fewer than four positions.

### 4.2 Merged filter

- Addresses: the union of the addresses of the group. Remove duplicates by decoded bytes. Keep the first string of each address.
- Topic0: the union of the topic0 values of the group. When no member constrains topic0, the filter does not constrain it.
- Topic positions 1, 2, and 3: the shared values of the group.
- Blocks: the page range. `log_filter` (`logs.rs:66-93`) builds the JSON.

The plan does not divide a group into chunks:

- The address union of a page is at most the address set of its partition.
- A static partition holds at most `maxAddrInPartition` addresses (`/packages/envio/src/FetchState.res:1698-1703`).
- A dynamic partition holds one contract (`/packages/envio/src/FetchState.res:1820-1891`). Its group carries the same addresses that each own read carries today.
- `maxAddressesPerRequest` equals `maxAddrInPartition` (`/packages/envio/src/ChainState.res:357`).
- Thus no config can make a merged read carry more addresses than `maxAddressesPerRequest`, except the dynamic case that sends the same addresses today. Chunk code has no reachable input. Section 4.4 covers a provider with a lower cap.

### 4.3 Pick

- For each member of a group, keep each log of the answer that `LogMatcher::new(member).matches(&log.address, &log.topics)` accepts. The multi-selection recheck uses the same match (`mod.rs:1145-1160`).
- A log can match two members. Both members receive the log. `read_page` removes exact repeats after routing (`mod.rs:851-887`), as it does today.
- A log that matches no member stays out of all lists. These logs are the overfetch of the address and topic0 union.
- `fetch_selection_logs` returns `Vec<Vec<RawLog>>` in selection order, as it does today. Thus the input of `recheck_head_blocks` (`mod.rs:1053-1077`) and the zero-bloom evidence do not change.
- Build each `LogMatcher` once for each page, not once for each log.

### 4.4 Failures of a merged read

| answer of the merged read | page range | action | effect on the source state |
| --- | --- | --- | --- |
| logs | any | pick for each member | none |
| filter-size refusal | any | fallback | REFUSED when the fallback succeeds |
| result cap (`is_result_cap_message`) | more than 1 block | return the error. `retry_result` shrinks the range with no wait (`mod.rs:956-965`) | none |
| result cap | 1 block | fallback | none |
| other JSON-RPC error, not a rate limit | 1 block | fallback | add 1 to the refusal count when the fallback succeeds. REFUSED at 3 |
| other JSON-RPC error | more than 1 block | return the error, as today | none |
| rate limit, timeout, transport error, malformed answer | any | return the error, as today | none |

Definitions:

- **Filter-size refusal**: a message that the new classifier `is_filter_size_refusal_message` in `classify.rs` accepts. It must accept the go-ethereum message `"exceed max addresses or topics per search position"`. go-ethereum sends this error when a filter exceeds `LogQueryLimit`, default 1000, for addresses or for the values of one topic position. It must also accept close forms such as `"too many addresses"`. It must refuse rate limits (`is_rate_limited_message`), result caps, and range limits.
- **Fallback**: the own reads of each member for this page, through `request_logs` (`mod.rs:989-1004`). The page awaits all of them. The first failure decides the page, as in `fetch_selection_logs` today.
- A failure in one group does not cancel the reads of other groups. The page awaits all reads, then the first failure decides.

When the fallback fails, the fallback error decides the page. That page does not change the source state.

### 4.5 Source state

- Add two fields to `EvmRpcClient` (`mod.rs:345-380`), beside `zero_bloom_trust`:
  - `merged_range_reads: AtomicU8`, with the values `MERGED_READS_ALLOWED` and `MERGED_READS_REFUSED`. REFUSED is sticky.
  - `merged_range_read_refusals: AtomicU8`, the count for the generic row of section 4.4.
- Add `const MERGED_READ_REFUSALS_BEFORE_OWN_READS: u8 = 3`.
- When the state is REFUSED, the page sends own reads for all selections, as today.
- Each source has its own client, so each fallback provider gets its own state from its own answers.
- When the state changes to REFUSED, log one WARN for each source:
  - Message: `"The RPC provider refused one eth_getLogs for several log selections, so each selection is read on its own."`
  - Fields: `providerMessage`, `selections`, `addresses`.

### 4.6 What does not change

- The stat label of a merged read is `eth_getLogs` (`logs.rs:52-59`). Metric names and labels do not change.
- The head checks, the recheck plan, bloom trust, and `BehindHead` handling.
- The block interval logic (`interval.rs`). An error at more than one block goes through `retry_result` (`mod.rs:918-985`), as today.
- The HyperSync source.

Add one TRACE log for each merged read, with the fields `fromBlock`, `toBlock`, `selections`, `addresses`, `returnedLogs`, and `pickedLogs`. The difference between `returnedLogs` and `pickedLogs` shows the overfetch.

### 4.7 Phase 2: a merged filter for a multi-selection recheck

Today `recheck_block_unfiltered` reads one block by hash with no filter (`mod.rs:1289-1346`).

Change:

- Rename it to `recheck_block_merged`. Let `request_block_logs` (`logs.rs:143-154`) take a topic list and an address list.
- Addresses: the union of the member addresses when all members are Listed. When one member is address-free, the filter has no address key.
- Each topic position: the union of the member values when all members constrain that position. Otherwise `null`.
- This filter is never wider than the unfiltered read of today. On one block, a `null` position costs little, so phase 2 does not use the group rule of section 4.1.
- The fallbacks do not change. A result cap goes to the filtered reads of each selection. A refused read by hash goes to a read by number.

Reason: a provider that requires an address refuses the unfiltered read with `-32701`. `hash_read_refusal` maps that error to `BehindHead` (`mod.rs:281-285`). The source then retries as for a lagging node, and the events of that block stay missing.

Ship phase 2 in a separate pull request, after phase 1 is measured (decision D6).

### 4.8 Switch

- Add `ENVIO_RPC_MERGED_LOG_READS` to `Env.Configurable.SyncConfig` (`/packages/envio/src/Env.res:194-204`), with `S.bool` and the fallback `true`.
- Pass it to the client config as `mergedLogReads: bool` in `/packages/envio/src/sources/EvmRpcClient.res` (type `cfg` and `make`), and as `merged_log_reads: bool` in `EvmRpcClientConfig` (`mod.rs:45-61`).
- When the value is `false`, `fetch_selection_logs` sends own reads for all selections, as today. The source state of section 4.5 stays ALLOWED but has no effect.
- The switch does not disable phase 2.

## 5. Invariants

- I1: The merged filter returns each log that a member filter returns. The address union contains the member addresses. The topic0 union contains the member topic0 values. Positions 1 to 3 are equal by rule 2.
- I2: The pick of a member equals the answer of its own read. `LogMatcher` agrees with the provider filter for each case of `the_local_pick_agrees_with_the_filter_a_request_carries` (`logs.rs:334-440`).
- I3: One answer serves all members of a group. Thus the logs of the group cannot come from two replicas on two forks.
- I4: A merged read never carries more addresses than `maxAddressesPerRequest`, except the dynamic case of section 4.2.
- I5: A page that completes with own reads today also completes with this change. Each merged-only failure reaches the fallback at one block or before.

## 6. Expected effect

Let `g` be the mean count of `eth_getLogs` for each page after the change. It equals read groups plus address-free selections. The data in section 1.2 gives `1 <= g <= 2` for this fleet. The local testnet run of section 11.1 measures `g` (decision D4).

| environment | `eth_getLogs`/s before | after, `g = 1` to `2` | total RPC/s before | after |
| --- | ---: | ---: | ---: | ---: |
| main | 424.6 | 17 to 35 | 488.4 | 81 to 98 (-80% to -83%) |
| test | 121.3 | 5 to 10 | 140.9 | 25 to 30 (-79% to -82%) |

After this change, `eth_getBlockByNumber` (37.7/s) and `eth_blockNumber` (22.4/s) become the largest costs on main.

## 7. Risks

- R1 **Overfetch.** The filter is the cross product of the address union and the topic0 union. Assume that contract A emits many logs of an event that only contract B registers. Then the merged read returns those logs of A. The overfetch is limited to logs from our own addresses. The TRACE log of section 4.6 shows it.
- R2 **Backfill.** A backfill page sends one large read in place of S parallel reads. A dense range reaches a result cap sooner, so the block interval logic keeps ranges smaller. Backfill can take more time. Decision D1 accepts this risk. Record the backfill time of the local run in section 11.1.
- R3 **Unknown refusal wording.** A provider that refuses a large filter with an unknown message goes through the generic row of section 4.4. Each such page shrinks the range with `backoffMillis` (2000 ms) between steps, down to one block. The source changes to REFUSED after 3 such pages.
- R4 **eRPC split on error.** With `getLogsSplitOnError: true`, a merged read that fails upstream can become several upstream requests. Upstream counts can then exceed the envio counts. The envio metrics do not show this.
- R5 **Latency.** The provider answers one merged read where it answered S reads in parallel before. Watch `envio_source_request_seconds_total` for `eth_getLogs`.
- R6 **Compute Units.** The upstreams bill Compute Units (decision D5). The CU saving equals the request saving only when the CU weight of one `eth_getLogs` does not change with the address count, the block range, or the response size. This spec does not hold the CU table of each upstream. Before the rollout, read the CU weight of `eth_getLogs`, `eth_getBlockByNumber`, and `eth_blockNumber` for each upstream in the eRPC config. Then compute the CU saving from the measured request rates. eRPC retries (`maxAttempts: 4`) multiply the CU of a failed read.

## 8. Implementation steps

1. `classify.rs`: add `is_filter_size_refusal_message`.
2. `range_reads.rs` (new): add `RangeRead`, `plan_range_reads`, and `merge_selections_for_range`. Register the module in `mod.rs`.
3. `mod.rs`:
   - `fetch_selection_logs` runs the plan when the state is ALLOWED, and own reads when it is REFUSED.
   - Add `read_merged_range`. It sends the merged read, picks the logs, and applies section 4.4.
   - Add the two state fields, the constant, and `warn_merged_range_read_refusal`.
   - Add `merged_log_reads` to `EvmRpcClientConfig` and keep it on `EvmRpcClient`.
4. Switch (section 4.8): `Env.res`, `EvmRpcClient.res`, and the call site in `EvmChain.makeSources` (`/packages/envio/src/sources/EvmChain.res`).
5. Phase 2, separate pull request:
   - `range_reads.rs`: add `merge_selections_for_block`.
   - `logs.rs`: `request_block_logs` takes a topic list and an address list.
   - `mod.rs`: rename `recheck_block_unfiltered` to `recheck_block_merged` and use the merged block filter.
6. Update the tests of section 10.

## 9. Tests

Write each test before the code that it covers. Run it and see it fail. Each test uses one assert on the whole value.

### 9.1 User API tests (rung 1)

- File: new `packages/envio-tests/test/RpcMergedRangeReads_test.res`.
- Model: `RpcHeadBlockChecks_test.res`. Use a real `config.yaml`, a real schema, real handlers, and a local RPC server through `ServedEvmChain` and `MockRpcServer`.
- Use `~virtualTime=false` with the comment `// A real RPC source against a local server: its requests resolve on real I/O.`
- Use a fixed port that no other test file uses. Find a free one with `grep -rn "rpcPort\|Port = 18" packages/envio-tests/test/*.res`.
- The server records each `eth_getLogs` as one string:
  - Range read: `getLogs <from>-<to> a=<address count> t=<topic0 value count or *>[,<topic1>...]`.
  - Read by hash: `getLogs block <n> a=<address count> t=<...>`.
  - Example: `getLogs 21-24 a=6 t=1`.
- Faults, set for each test:
  - `FilterSizeLimit(n)`: a filter with more than `n` addresses gets `{"code": -32000, "message": "exceed max addresses or topics per search position"}`. go-ethereum uses code -32000 for an error that has no code of its own.
  - `MergedResultCap({block})`: a range read with more than one address that touches `block` gets `{"code": -32005, "message": "query returned more than 10000 results"}`.
  - `AddressRequired`: a filter with no `address` key gets `{"code": -32701, "message": "Please specify an address in your request"}`.
  - `RangeHole({block, answers})`: as in `RpcHeadBlockChecks_test.res`.

| id | name | config | steps | single assert | today |
| --- | --- | --- | --- | --- | --- |
| T1 | reads a quiet head range once for six contracts | six contracts, `Transfer` each | backfill to 20, height to 24, event at 24 | head range reads equal `["getLogs 21-24 a=6 t=1"]` | fails: six reads with `a=1` |
| T2 | gives each contract only its own logs out of one merged answer | TokenA `Transfer`, TokenB `Approval` | block 22: A `Transfer`, B `Approval`, A `Approval`, B `Transfer`, a `Transfer` from `holder` | `(seenIds, head range reads)` equal the A `Transfer` and B `Approval` ids, and `["getLogs 21-24 a=2 t=2"]` | fails on the reads |
| T3 | keeps a where-filtered event in its own read | TokenA and TokenB `Transfer`, TokenC `Transfer` with `where: { params: { to: holder } }` | as T1 | sorted head range reads equal `["getLogs 21-24 a=1 t=1,*,1", "getLogs 21-24 a=2 t=1"]` | fails: three reads |
| T4 | reads each selection on its own once the provider refuses the size of the merged filter | as T1, `FilterSizeLimit(1)` | height to 22 with an event at 22, then height to 24 with an event at 24 | `(seenIds, step 1 reads, step 2 reads, WARN messages)`. Step 1 is one refused `a=6` read and six `a=1` reads. Step 2 is six `a=1` reads. One WARN | fails: no merged read, no WARN |
| T5 | reads one dense block for each selection and merges again on the next page | as T1, `MergedResultCap({block: 22})` | height to 24, events at 22 and 24 | `(seenIds, sorted own reads of block 22, last range read)` equal the events, six `getLogs 22-22 a=1 t=1`, and `getLogs 23-24 a=6 t=1` | fails |
| T6 | keeps address-free selections apart from the merged read | TokenA and TokenB `Transfer`, a wildcard `Approval` | as T1 | sorted head range reads equal `["getLogs 21-24 a=0 t=1", "getLogs 21-24 a=2 t=1"]` | fails: three reads |
| T7 (phase 2) | asks a block that several selections want with their addresses when the provider requires an address | as T1, `AddressRequired` and `RangeHole({block: 22, answers: 1})` | height to 24, TokenA and TokenB events at 22 | `(seenIds, head reads by hash)` equal the two events at 22, and `["getLogs block 22 a=2 t=1"]` | fails: times out, the block stays missing |

Notes:

- T1 is the failing reproduction of the problem.
- T7 fails after phase 1 too. It is the failing reproduction for phase 2, and it goes in the phase 2 pull request.
- In T5, the range goes 21-24, 21-23, 21-22, then 21-21 with a merged read. Then 22-24, 22-23, then 22-22 with the fallback. Then 23-24 with a merged read. The assert checks the result, not each step.
- Use `indexer.infoAndAboveLogs()` for the WARN in T4.

### 9.2 Switch test

`Env.res` reads `ENVIO_RPC_MERGED_LOG_READS` one time, when the module loads. A user API test cannot set it for one scenario. Thus no rung-1 test can reach the `false` value from the outside. Test the client config field instead:

| id | file | name | single assert | today |
| --- | --- | --- | --- | --- |
| T8 | `packages/envio-tests/test/lib_tests/EvmRpcClient_test.res`, in `describe("EvmRpcClient - getNextPage via napi")` | sends one read for each selection when merged log reads are off | build the client with `mergedLogReads: false` and two contracts. The recorded `eth_getLogs` filters equal two filters with one address each | fails to compile: the field does not exist |

Add `mergedLogReads: true` to the current client builder of that file (`EvmRpcClient_test.res:13-24`).

### 9.3 Rust unit tests

| id | file | name | single assert |
| --- | --- | --- | --- |
| U1 | `range_reads.rs` | `listed_selections_with_equal_topics_past_topic0_share_one_read` | the `Vec<RangeRead>` for six selections. Two folded Listed selections merge. Two Listed selections with the same topic2 value merge. One address-free selection stays own. One Listed selection with a different topic1 value stays own |
| U2 | `logs.rs` | `a_merged_filter_returns_each_log_a_member_filter_returns` | for each (member, log) case: the own filter result, the merged filter result, and the pick on the merged answer. Use `filter_returns` (`logs.rs:214-243`). Pick equals own filter. Merged filter is true whenever own filter is true |
| U3 | `classify.rs` | `filter_size_refusals_are_told_from_caps_throttling_and_range_limits` | true for the go-ethereum message and `"too many addresses"`. False for `"limit exceeded"`, `"query returned more than 10000 results"`, `"rate limit exceeded"`, `"block range too large"`, `"header not found"` |
| U4 (phase 2) | `range_reads.rs` | `a_block_filter_for_several_selections_is_never_wider_than_an_unfiltered_read` | the filter has no address key when one member is address-free. A position is `null` when one member leaves it open. Otherwise each position holds the union |

## 10. Current tests to update

These files record the shape or count of `eth_getLogs` requests:

- `packages/envio-tests/test/RpcHeadBlockChecks_test.res` (40 references)
- `packages/envio-tests/test/RpcSourceContract_test.res` (21)
- `packages/envio-tests/test/RpcSource_test.res` (11)
- `packages/envio-tests/test/lib_tests/EvmRpcClient_test.res` (11)
- `packages/envio-tests/test/lib_tests/Metrics_test.res` (12)
- `packages/envio-tests/test/NearHeadAddressFreeServed_test.res` (8)
- `packages/envio-tests/test/ResponseBlocksMetric_test.res`, `SourceQueryRetry_test.res`, `RpcIndexerE2e_test.res`, `RpcRollback_test.res`, `MultichainStuckAtHead_test.res`, `RpcIndexerRetryE2e_test.res`, `RpcIndexerSharedFieldsE2e_test.res`, `RpcRealtimePolling_test.res`

Rules:

- Change only the expected count and shape of requests.
- When an expected indexed event must change, stop. That change is a defect in the implementation.
- In `RpcHeadBlockChecks_test.res`, set each `RangeHole` and `LaggingReplica` answer count to the count of range reads that a page now sends. Many tests use 6 for six own reads.
- In `RpcHeadBlockChecks_test.res`, the recorder labels a read by hash `unfiltered` or `filtered` (`getLogs` function). For phase 2, add the label `merged` for a filter with more than one address. Rename the tests that say "one unfiltered read".

## 11. Measurement and rollout

### 11.1 Local testnet measurement (decision D4)

The user runs the cfg-api testnet indexer on a local machine. The agent measures it. The local run has no cluster write.

1. The user starts the testnet indexer with the current build. This is the baseline.
2. When all chains report `envio_progress_ready` 1, the agent runs the script below for 300 s or more.
3. The user starts the same indexer with the build of this change, with `LOG_LEVEL=trace`.
4. When all chains report `envio_progress_ready` 1, the agent runs the script again.
5. The agent reads `eth_getLogs` per page for each chain. That value is `g`.
6. The agent reads the TRACE lines of section 4.6. The sum of `returnedLogs` minus `pickedLogs` is the overfetch.
7. The agent runs the build of this change again with `ENVIO_RPC_MERGED_LOG_READS=false` and confirms that `eth_getLogs` per page returns to the baseline.

The metrics server listens on `ENVIO_INDEXER_PORT`, else `METRICS_PORT`, else 9898 (`/packages/envio/src/Env.res:39-41`). Set `PORT` to that value.

The script divides by the real interval:

```sh
PORT=9898
curl -s localhost:$PORT/metrics -o /tmp/m1.txt
sleep 300
curl -s localhost:$PORT/metrics -o /tmp/m2.txt
python3 - <<'PY'
import re
from collections import defaultdict
def load(path):
    data = {}
    for line in open(path):
        if line.startswith('#') or not line.strip():
            continue
        key, value = line.rsplit(' ', 1)
        data[key] = float(value)
    return data
a, b = load('/tmp/m1.txt'), load('/tmp/m2.txt')
dt = b['envio_process_metric_time_seconds'] - a['envio_process_metric_time_seconds']
rate = lambda key: (b[key] - a.get(key, 0.0)) / dt
by_method, logs_by_chain, pages = defaultdict(float), defaultdict(float), {}
for key in b:
    chain = re.search(r'chainId="(\d+)"', key)
    if key.startswith('envio_source_request_total') and 'source="RPC' in key:
        method = re.search(r'method="([^"]+)"', key).group(1)
        by_method[method] += rate(key)
        if method == 'eth_getLogs':
            logs_by_chain[chain.group(1)] += rate(key)
    if key.startswith('envio_fetching_block_range_total{'):
        pages[chain.group(1)] = rate(key)
print(f'dt={dt:.1f}s total RPC={sum(by_method.values()):.1f}/s')
for method, value in sorted(by_method.items(), key=lambda item: -item[1]):
    print(f'  {value:8.2f}/s {method}')
for chain in sorted(pages, key=int):
    per_page = logs_by_chain[chain] / pages[chain] if pages[chain] else float('nan')
    print(f'  chain {chain:>6} pages={pages[chain]:.2f}/s eth_getLogs/page={per_page:.1f}')
PY
```

Acceptance for the local run, and later for test and main:

- `eth_getLogs` per page falls from the baseline (21 to 30 on main, 22 to 26 on test) to `g`, with `1 <= g <= 2`.
- Total RPC req/s falls into the range of section 6.
- `envio_progress_block` follows `envio_source_known_height` as before. `envio_progress_ready` stays 1.
- `envio_progress_events` keeps its rate.
- `eth_getLogs (head block recheck)` stays near 3.4/s on main.
- No WARN from section 4.5 appears with the eRPC source.
- `envio_source_request_seconds_total` for `eth_getLogs`, divided by the request count, stays below 200 ms for each chain.

### 11.2 Rollout

- Do the rollout only after the local run of section 11.1 passes.
- Before the rollout, compute the CU saving with the CU table of each upstream (R6).
- A deploy to the cluster is a write. Show each `kubectl` or `helm` command and get consent before you run it.
- Deploy to `test` first. Measure for 30 minutes or more. Then deploy to `main`.
- To roll back fast, set `ENVIO_RPC_MERGED_LOG_READS=false` on the indexer and restart it. This is also a cluster write. To roll back fully, deploy the previous image.

## 12. Follow-ups (separate specs)

Measured after phase 1 on 2026-11-18: total 87.50 req/s on main, of which headers 37.29, `eth_getLogs` 23.50, height polls 22.82, rechecks 3.87. Section 15 holds the full result. The items below use these numbers.

- F1 **Header sharing across partitions.** Both partitions read the same blocks, and `plan_blocks` always re-reads a checked block instead of asking the store (`/packages/cli/src/evm_rpc_source/enrich.rs:507-519`). `Inflight` shares only concurrent reads (`inflight.rs:1-8`). The measured duplicate cost is 4.8 req/s, 143 by 1.26 and 42161 by 1.04. A short per-source cache keyed on block and hash removes it. Do not serve a block that has become a recheck candidate from the cache.
- F2 **Height polls.** No stream is available (decision D7), so the 22.82 req/s of `eth_blockNumber` must fall by other means. The feed polls once as soon as a wait starts (`/packages/envio/src/sources/HeightFeed.res:374-394`), so each page cycle buys one poll. The measured rate tracks the page rate on the fast chains: 8453 2.02 against 2.16 pages/s, 5042 1.95 against 1.99, 98866 2.10 against 2.35. One chain has one source, so the floor is one poll per chain per interval, 15.0 req/s. Add a minimum-age gate: a new waiter sleeps out the rest of the interval when the last answer is younger than the cadence. The saving is 7.8 req/s and the cost is at most one interval of head detection. Raising `pollingInterval` alone saves much less, because it does not gate the first poll.
- F3 **One log read per page.** Reads are 1.37 per page. Two causes: the group key requires equal values at topic positions 1 to 3 (`/packages/cli/src/evm_rpc_source/range_reads.rs:37-56`), and an address-free selection never merges (`range_reads.rs:61-68`). A per-position union is a superset and keeps exactness. Merge an address-free selection with the listed ones only on a one-block page, where the answer is bounded by one block. Estimated saving 2 to 4 req/s.
- F4 **Partition merge at the head.** Static partitions never merge (`/packages/envio/src/FetchState.res:491-496`). Pages fall from 17.1 to 8.6 per second, `eth_getLogs` by about 11.7 req/s, and the height polls of the page-bound chains by about half. It overlaps F1 and F2. The net effect is 12 to 18 req/s, at high risk and large effort.
- F5 **Do not reduce `HEAD_CHECK_DISTANCE`.** Every page block already sits inside the 200-block window (`head_checks.rs:43`), because the largest page is 24.5 blocks. The saving is zero, and the change weakens the lagging-replica depth.
- F6 **Do not gate the chain 56 rechecks.** They cost 2.02 req/s, and they are most likely bloom false positives. They are also the only proof against a replica that answers a block with none of our logs (`head_checks.rs:16-17`).
- F7 **JSON-RPC batching.** A batch turns 37.29 header HTTP requests into about 17.1, one for each page. Compute Units do not change when the proxy bills each call.
- F8 **eRPC header cache.** Add `eth_getBlockByNumber` to a short unfinalized memory policy of 1 to 2 s. This catches a duplicate header read inside the second. It overlaps F1 and carries the same reorg risk.
- F9 **Unrelated finding.** `fallbackStallTimeout` has no reader. Only `Config.res` and `EvmChain.res` refer to it.

## 13. Decisions

The user made these decisions on 2026-11-17, and D7 on 2026-11-24.

| id | question | decision | where the spec applies it |
| --- | --- | --- | --- |
| D1 | Which pages use the merged read? | All pages, backfill and head. Watch the backfill time (R2) | 4.1 |
| D2 | What does a one-block page do on an unknown refusal? | Fall back to own reads. The source changes to REFUSED after 3 such pages where the own reads succeed | 4.4, 4.5 |
| D3 | A switch to disable merged reads? | Yes. `ENVIO_RPC_MERGED_LOG_READS`, default `true` | 4.8, 9.2, 11.2 |
| D4 | How to confirm `g`? | The user runs the testnet indexer on a local machine. The agent measures it | 6, 11.1 |
| D5 | How do the upstreams bill? | Compute Units | R6, 11.2 |
| D6 | How does phase 2 ship? | In a separate pull request, after phase 1 is measured | 4.7, 8 |
| D7 | Is a WebSocket height stream available? | No stream for now. The proxy serves HTTP only, and the deploy config holds one HTTP URL for each chain. Reduce the poll count with the F2 gate instead | F2 |

### 13.1 Open items

- The CU weight of `eth_getLogs`, `eth_getBlockByNumber`, and `eth_blockNumber` for each upstream in the eRPC config (R6). Read it before the rollout.
- The composition of the 1.37 log reads per page, and the false-positive share of the chain 56 rechecks. Both need the TRACE lines (section 4.6), which need a log level of `trace`.

## 14. Final step: run the tests

```sh
SVM_TARGET_PLATFORM=linux-amd64 cargo test --lib -p envio evm_rpc_source
SVM_TARGET_PLATFORM=linux-amd64 cargo build --lib
mkdir -p node_modules/envio-linux-x64
cp target/debug/libenvio.so node_modules/envio-linux-x64/envio.node
printf '{"name":"envio-linux-x64","version":"0.0.1-dev","main":"envio.node"}\n' > node_modules/envio-linux-x64/package.json
cd packages/envio-tests
pnpm rescript
pnpm vitest run RpcMergedRangeReads RpcHeadBlockChecks RpcSourceContract RpcSource_test EvmRpcClient_test Metrics_test NearHeadAddressFreeServed ResponseBlocksMetric SourceQueryRetry RpcIndexerE2e RpcRollback MultichainStuckAtHead RpcIndexerRetryE2e RpcIndexerSharedFieldsE2e RpcRealtimePolling
pnpm lint
```

## 15. Measured result of phase 1 (2026-11-18)

Pods: `cfg-api-v4-main-eu-pr-20261118-01-indexer-579c7897-xsmsb` and `cfg-api-v4-test-eu-pr-20261117-01-indexer-65d6df794-xrptl`, both from `origin/main` at `de189f2c5`. Windows: 468 s before, 306 s after. The interval comes from the delta of `envio_process_metric_time_seconds`. All access was read-only.

| metric | main before | main after | change | test before | test after | change |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `eth_getLogs` req/s | 400.25 | 23.50 | −94.1% | 121.3 | 5.97 | −95.1% |
| total RPC req/s | 462.58 | 87.50 | −81.1% | 140.9 | 25.13 | −82.2% |
| `eth_getBlockByNumber` | 37.41 | 37.29 | flat | 13.4 | 13.17 | flat |
| `eth_blockNumber` | 21.48 | 22.82 | flat | 6.2 | 5.97 | flat |
| `eth_getLogs (head recheck)` | 3.43 | 3.87 | flat | 0.07 | 0.03 | flat |
| pages/s | 17.14 | 17.14 | flat | 5.12 | 4.20 | same work |
| events/s | 10.90 | 11.27 | same work | 3.47 | 3.48 | same work |

- `eth_getLogs` per page fell from 21 to 30 to 1 to 3 on every chain.
- All chains report `envio_progress_ready` 1, and progress is 0 to 9 blocks behind the known height.
- Zero rate-limited seconds, and zero merged-read refusal warnings. The proxy accepts the merged filter.
- Time for each `eth_getLogs` did not grow: 18 to 29 ms on most chains. Chain 59144 fell from 866 to 73 ms, and 36900 from 116 to 20 ms.
- The result matches section 6: the prediction was 81 to 98 req/s on main, and 25 to 30 on test.
- `g` is 1 to 3, not the 1 to 2 of section 6. The extra reads are the address-free and `where`-constrained selections of F3.
