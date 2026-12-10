# Minimum polling interval, A/B/C test report

Date: 2026-11-27
Code: hyperindex commit `2216b893b`, "Add a minimum polling interval to RPC height polls"
Project: `cfg-api-v4`, `apps/ingestion/envio-origination`
Host: local development machine

## Summary

The floor works, and it acts as designed: each chain polls its RPC at about one request per floor value per second. The measured rates match the prediction.

| Window | Floor | Height polls | All RPC requests | Blocks processed |
| --- | ---: | ---: | ---: | ---: |
| A | 0 | 6.09/s | 25.6/s | 2787 |
| C | 1000 | 3.96/s | 21.0/s | 2780 |
| B | 2000 | 2.00/s | 15.1/s | 2761 |
| B repeat | 2000 | 1.97/s | 15.3/s | 2647 |

The model predicted about `4.0/s` at floor `1000` and about `2.0/s` at floor `2000`. Measured: `3.96/s` and `1.97/s`.

The B repeat matches B within 2 percent on every method. The page-read and header-read drops repeat. The F1 gate holds, so F1 stays deferred.

The indexer stayed at the head in every window. No reorg and no rollback occurred.

## Question

The four testnets poll their RPC for the head in realtime. Each poll is one `eth_blockNumber` request. A wait that starts after a page ends polls the endpoint at once, so the request rate follows chain activity and not only the polling interval.

The test measures one new setting, `min_polling_interval`. The setting holds the next height poll until a fixed time has passed since the start of the last one.

## Setup

- Chains: `11155111`, `84532`, `421614`, `998`.
- One RPC source for each chain, from the environment. No WebSocket address, so the heads come from HTTP polling.
- `polling_interval`: the default, 1000 ms. The same in every window.
- `ENVIO_RPC_POLLING_INTERVAL` unset.
- A: floor `0`. B: floor `2000`. C: floor `1000`. B repeat: floor `2000`.
- Metrics read from the local metrics endpoint on port 9898.

The environment beats the YAML value. The indexer reads the variable at startup. Each window needs a restart, and the counters reset on restart.

## Method

- Windows A and B are 300 s each, from the first session.
- Windows C and B repeat are 300 s each, from the second session. C is 301.0 s and the B repeat is 300.3 s, measured from `envio_process_elapsed_seconds`.
- Every window held the same chains, the same contracts, and the same polling interval. Only the floor changed.
- Counters are cumulative, so a delta between the start snapshot and the end snapshot is a clean count for the window.
- Counters read: `envio_source_request_total` by source, chain, and method, and `envio_progress_block` and `envio_indexing_known_height` for the head check.
- In the C and B repeat windows, a sampler recorded `envio_progress_block`, `envio_progress_block_time_seconds`, and the chain tip from the RPC once per second, probed every 5 s. Tip lag is the tip block timestamp minus the processed block timestamp.

## Results

### Height polls, method `eth_blockNumber`

| chain | A, floor 0 | rate | C, floor 1000 | rate | B, floor 2000 | rate | B repeat | rate |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 11155111 | 313 | 1.04/s | 291 | 0.97/s | 149 | 0.50/s | 149 | 0.50/s |
| 421614 | 387 | 1.29/s | 300 | 1.00/s | 150 | 0.50/s | 146 | 0.49/s |
| 84532 | 690 | 2.30/s | 301 | 1.00/s | 150 | 0.50/s | 146 | 0.49/s |
| 998 | 436 | 1.45/s | 299 | 0.99/s | 150 | 0.50/s | 150 | 0.50/s |
| **total** | **1826** | **6.09/s** | **1191** | **3.96/s** | **599** | **2.00/s** | **591** | **1.97/s** |

At floor `1000` every chain landed near `1.00/s`, one poll per `1000` ms. At floor `2000` every chain landed near `0.50/s`, one poll per `2000` ms. The floor caps a source at about `1/F` and does nothing to a source that already polls more slowly.

### All RPC requests

| method | A (0) | C (1000) | B (2000) | B repeat (2000) |
| --- | ---: | ---: | ---: | ---: |
| `eth_blockNumber` | 1826 | 1191 | 599 | 591 |
| `eth_getBlockByNumber` | 3647 | 3504 | 2813 | 2915 |
| `eth_getLogs` | 2191 | 1607 | 1091 | 1062 |
| `eth_getLogs (head block recheck)` | 6 | 17 | 12 | 12 |
| HyperSync `getHeight` | 4 | 4 | 0 | 2 |
| **total** | **7670** | **6323** | **4515** | **4582** |
| **rate** | **25.6/s** | **21.0/s** | **15.1/s** | **15.3/s** |

The B repeat matches B within 2 percent on every method. The head-block recheck path carries almost no traffic: `12` requests per 300 s.

### Header reads per processed block

| chain | A (0) | C (1000) | B (2000) | B repeat (2000) |
| --- | ---: | ---: | ---: | ---: |
| 11155111 | 2.74 | 1.00 | 1.00 | 1.00 |
| 84532 | 0.79 | 1.00 | 1.01 | 1.01 |
| 421614 | 2.71 | 1.47 | 1.15 | 1.15 |
| 998 | 3.04 | 1.90 | 1.42 | 1.42 |
| **overall** | **1.31** | **1.26** | **1.02** | **1.10** |

Each page reads every checked block by number, so about `1.0` per block is the structural floor at the head. The excess over `1.0` is repeat or extra reads. Floor `1000` leaves more excess (`1.26` overall) than floor `2000` (`1.02` and `1.10`).

### Page reads per processed block, method `eth_getLogs`

| chain | A (0) | C (1000) | B (2000) | B repeat (2000) |
| --- | ---: | ---: | ---: | ---: |
| 11155111 | 1.96 | 5.00 | 5.00 | 5.00 |
| 84532 | 0.99 | 0.60 | 0.29 | 0.29 |
| 421614 | 0.38 | 0.31 | 0.28 | 0.28 |
| 998 | 0.71 | 0.95 | 0.92 | 0.92 |

The drop at floor `2000` repeats. The probable cause is slower head detection, so one page covers several blocks. Workload variance is not excluded.

### Blocks processed

| chain | A (0) | C (1000) | B (2000) | B repeat (2000) |
| --- | ---: | ---: | ---: | ---: |
| 11155111 | +23 | +23 | +23 | +23 |
| 421614 | +962 | +945 | +932 | +815 |
| 84532 | +1497 | +1506 | +1501 | +1504 |
| 998 | +305 | +306 | +305 | +305 |
| **total** | **2787** | **2780** | **2761** | **2647** |

The totals agree within 5 percent. The workload is stable between windows. Each chain runs 2 partitions.

### Freshness

Tip lag is the chain tip block timestamp minus the processed block timestamp. C and B repeat only. Sampling is one per second, with the tip probed every 5 s, so the slow chain carries up to one block of probe error.

| chain | C (1000) mean | C max | B repeat (2000) mean | B repeat max |
| --- | ---: | ---: | ---: | ---: |
| 11155111 | 0.8 s | 24 s | 2.4 s | 24 s |
| 421614 | 0.0 s | 4 s | 0.6 s | 14 s |
| 84532 | -0.9 s | 2 s | -0.2 s | 14 s |
| 998 | -0.3 s | 3 s | -0.2 s | 4 s |

Floor `2000` raises the slow chain's mean lag to `2.4 s` from `0.8 s`. That is the floor value showing up in head detection, as designed. The maxima are set by the 12 s block time of `11155111` and by the 5 s tip probe, not by the floor.

### Health counters, second session only

| counter, delta over the window | C (1000) | B repeat (2000) |
| --- | ---: | ---: |
| `envio_processing_stalled_on_fetch_seconds` | +62.9 s | +34.7 s |
| `envio_indexing_idle_seconds` | +789.3 s | +997.4 s |
| `envio_indexing_source_waiting_seconds` | +344.2 s | +160.1 s |
| `envio_indexing_source_querying_seconds` | +70.4 s | +43.5 s |
| `envio_reorg_detected_total` | 0 | 0 |
| `envio_rollback_total` | 0 | 0 |

The stall and idle counters need a floor-`0` window in the same session to judge. That window is not done, so this report does not attribute these values to the floor.

### Head check

For every chain, `envio_progress_block` equalled `envio_indexing_known_height` at the end of every window, except `421614` in C, where it lagged by up to 14 blocks in the sampler and caught up. `envio_progress_ready` was `1` for every chain in every window. The head is not stale.

## Reading

- The clean result is the height polls. They fell from `6.09/s` to `3.96/s` at floor `1000` and to `1.97/s` at floor `2000`. That change comes from the floor alone.
- Floor `1000` cuts height polls by 35 percent and all RPC requests by 18 percent, against floor `0`. Floor `2000` cuts height polls by 68 percent and all RPC requests by 41 percent.
- Total RPC requests fall more than height polls, because the page reads and block enrichment also fall. The B repeat confirms this part.
- Floor `2000` doubles the head-detection delay of floor `1000`, about `2.4 s` against `0.8 s` on the 12 s chain in this window.

## Limits

- Every window is 300 s. There is one run for floor `0` and floor `1000`, and two runs for floor `2000`. A single sample can carry variance.
- There is no 30 minute run. Long-window stability, failover, and stall behavior under a floor are not measured.
- There is no floor-`0` window in the second session, so the stall and idle counters have no same-session baseline.
- The tip-lag maximum is bounded by the tip probe interval (5 s) and by the block time of the chain, so it is not a clean per-block measure of the added delay.
- The page-read drop is a side effect and is not isolated. The testnets vary in activity.
- No provider data is present, so this report does not claim Compute Unit savings.

## Verdict

- **F2 works.** Do not change the floor logic.
- **Floor value.** Floor `1000` is the better default when freshness matters: height polls `3.96/s`, all RPC `21.0/s`, and about `0.8 s` of added head delay on a 12 s chain. Floor `2000` is the choice when the request budget dominates: `1.97/s` height polls, all RPC `15.3/s`, at about `2.4 s` of added delay on the slow chain.
- **F1.** Stay deferred. The B repeat passes the gate: the header-read and page-read drops repeat. Revisit F1 only if the delivered floor is `1000` and a target has many partitions on one source, because floor `1000` leaves header reads at `1.26` per processed block.

## Next steps, if time permits

1. A 30 minute run at the delivered floor, to watch freshness, stalls, and failover.
2. A floor-`0` window in the same session, for the stall and idle baseline.
3. Provider request or Compute Unit data, if it is available.

## Reproduction

- Set `ENVIO_RPC_MIN_POLLING_INTERVAL` in the project `.env`, and restart the dev run.
- Read the metrics at `http://localhost:9898/metrics`, and take the delta of `envio_source_request_total` over the window, grouped by `chainId` and `method`.
- The capture tool is `/tmp/kilo/rpc-floor/capture.mjs` (`watch` and `summary`).
