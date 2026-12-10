# RPC request reduction for cfg-api-v4

Status: findings and plan for review. No code changes yet.
Date: 2026-11-17.
Author: session with the hyperindex repo.

## 1. Case

The indexer sends most of its RPC requests as `eth_getLogs`. On the main
environment this is 86% of 1192 requests/s. The reads are one per selection per
page. Every chain is caught up and the head is quiet, so most reads return no
logs. The fleet indexes about 25 events/s. That is about 40 RPC requests for
each event.

Two commits are on the fork `main` and not in upstream:
`5188e6636` ("Read one unfiltered block for a head recheck that several
selections want") and `ba6616c9d` ("Trust a filled logsBloom to stop rechecking
empty RPC head blocks"). Together they removed the per-selection head-block
recheck on empty blocks. The recheck is now 0.4% of the main requests and 0.02%
of the test requests. The remaining cost is the page range read.

The next step is to collapse the page range read across selections. This is the
same shape as the recheck collapse for one block.

## 2. Scope and access

- Kubeconfig: `~/.kube/alpha.yaml`. The file name is `alpha.yaml`, not
  `aplha.yaml`.
- Context: `eio-core-k8s-alpha`.
- Namespace: `cfg-api`.
- Indexer pods:
  - `cfg-api-v4-main-eu-pr-20261116-01-indexer-7fd6f46687-zqjps`
  - `cfg-api-v4-test-eu-pr-20261116-02-indexer-8d47878bf-49js7`
- Image: `ghcr.io/centrifuge/api-v4/event-lake@sha256:da8872...` (the pod label
  `app.kubernetes.io/version` is `sha-8d735b8`).
- Process uptime at the sample: 12,124 s. The main pod restarted once, 3 h 10 m
  before the sample.
- The metrics come from pod port 8080 at `/metrics` over a port-forward. The
  session made no cluster write.

## 3. Measurements

All rates are 60 s deltas of `envio_source_request_total`, divided by 60. The
metrics are cumulative counters since process start.

### 3.1 Main environment, request rate by method

| method | req/s | share |
| --- | ---: | ---: |
| `eth_getLogs` (page range read) | 1025.4 | 86.0% |
| `eth_getBlockByNumber` (head checks) | ~90 | 7.5% |
| `eth_blockNumber` (height poll) | ~46 | 3.9% |
| `eth_getLogs (head block recheck)` | ~5 | 0.4% |
| total RPC | 1192.4 | 100% |

`heightPush` (HyperSync SSE) is about 28/s. It is not an RPC read.

Verbatim rows from the sample (top rows by rate):

```
 159.00/s  chain 98866  eth_getLogs
 140.45/s  chain 8453   eth_getLogs
 122.98/s  chain 56     eth_getLogs
 106.40/s  chain 5042   eth_getLogs
 101.58/s  chain 43114  eth_getLogs
  87.27/s  chain 1672   eth_getLogs
  59.03/s  chain 10     eth_getLogs
  52.90/s  chain 999    eth_getLogs
  52.90/s  chain 143    eth_getLogs
  49.70/s  chain 196    eth_getLogs
  45.05/s  chain 42161  eth_getLogs
  26.60/s  chain 4663   eth_getLogs
  23.48/s  chain 4663   eth_getBlockByNumber
  12.73/s  chain 8453   eth_getBlockByNumber
  12.57/s  chain 1      eth_getLogs
  11.43/s  chain 143    eth_getBlockByNumber
  11.13/s  chain 8453   heightPush
  10.88/s  chain 42161  eth_getBlockByNumber
   9.00/s  chain 59144  eth_getLogs
   7.02/s  chain 98866  eth_getBlockByNumber
   5.67/s  chain 56     eth_getBlockByNumber
   5.42/s  chain 5042   eth_getBlockByNumber
   5.30/s  chain 98866  eth_blockNumber
   5.03/s  chain 8453   eth_blockNumber
   4.93/s  chain 5042   eth_blockNumber
   4.50/s  chain 56     eth_getLogs (head block recheck)
total rpc req/s = 1192.37
```

### 3.2 Test environment, request rate by method

| method | req/s | share |
| --- | ---: | ---: |
| `eth_getLogs` | 114.67 | 86.4% |
| `eth_getBlockByNumber` | 12.29 | 9.3% |
| `eth_blockNumber` | 5.73 | 4.3% |
| `eth_getLogs (head block recheck)` | 0.02 | 0.02% |
| `getHeight` | 0.02 | 0.02% |
| total | 132.73 | 100% |

### 3.3 Main environment, cumulative totals by chain

These are totals since process start (12,124 s).

```
chain  getLogs  blockByNumber  recheck  blockNumber
1        58348          1209       960      12876
10      256450          9512      1219      17078
56      618754         27040     20922      21762
143     120198         29208       257       6739
196     226086         19632        12      17029
999     260314         20134      2273      17215
1672    191385         56792        18       7638
4663    125132        111892      7919      16071
5042    537684         26406         9      24164
8453    667590         63051       685      22914
36900    26082          2770       121       5089
42161   198637         49381        26      15131
43114   308100         11137      5509      13322
59144    34950          1366       273      11564
98866   743643         31317       642      23301
```

### 3.4 Work produced

`envio_progress_events` rate (events/s by chain, 60 s delta):

```
8453  6.85
56    5.93
98866 3.52
5042  2.73
4663  1.55
43114 1.40
```

The fleet total is about 25 events/s. The main environment sends 1026
`eth_getLogs`/s for those events. That is about 40 requests for each event.

`envio_processing_handler_total` did not move in the sample, so the handlers are
not the cost.

### 3.5 State of the chains

Every chain is caught up. `envio_progress_block` equals `envio_source_known_height`
within one or two blocks, and `envio_progress_ready` is 1 for all chains.

`envio_indexing_source_rate_limited_seconds` is 0 for all chains. The source is
not rate limited.

Many chains are idle. `envio_indexing_idle_seconds` of 12,124 s:

```
1      11977
10     11677
56     10434
5042   11662
8453   10760
43114  10191
59144  11210
98866   9589
```

The logs agree. The indexer prints:

```
WARN: No new blocks detected within 20s. Polling will continue at a reduced rate.
WARN: No new blocks detected within 20s. Continuing polling with secondary RPC sources from the configuration.
    source: "RPC (cfg-api-erpc-eu-v0-5:4000)"
```

The head is quiet, and the reads still go out.

### 3.6 Topology

- `envio_indexing_partitions` is 2 for most chains, and 1 for 4663, 36900, and
  59144. Two partitions poll the head independently for one chain.
- `envio_indexing_addresses` per chain: 1: 265, 10: 82, 56: 128, 143: 103,
  196: 85, 999: 89, 1672: 91, 4663: 28, 5042: 70, 8453: 142, 36900: 27,
  42161: 181, 43114: 124, 59144: 30, 98866: 108.
- Contract entries per chain from `/discovery`: 53 to 72.

## 4. Reproduction

### 4.1 Read the metrics

Find the pod and forward its port:

```sh
kubectl --kubeconfig ~/.kube/alpha.yaml -n cfg-api get pods \
  | grep -E "v4-(main|test)-eu-pr-.*indexer"

kubectl --kubeconfig ~/.kube/alpha.yaml -n cfg-api port-forward \
  pod/cfg-api-v4-main-eu-pr-20261116-01-indexer-7fd6f46687-zqjps 18080:8080
```

Read one snapshot in a second shell:

```sh
curl -s localhost:18080/metrics -o /tmp/m1.txt
sleep 60
curl -s localhost:18080/metrics -o /tmp/m2.txt
```

Compute the rates:

```sh
python3 - <<'PY'
import re
def load(p):
    d={}
    for line in open(p):
        line=line.strip()
        if line.startswith('#') or not line: continue
        m=re.match(r'^([a-zA-Z0-9_]+)(\{[^}]*\})?\s+([0-9.eE+-]+)$', line)
        if m: d[line.rsplit(' ',1)[0]]=float(m.group(3))
    return d
a=load('/tmp/m1.txt'); b=load('/tmp/m2.txt')
rows=[]
for k,v in b.items():
    if k in a and 'envio_source_request_total' in k and v-a[k]>0:
        rows.append((v-a[k], k))
rows.sort(reverse=True)
tot=0
for d,k in rows:
    chain=re.search(r'chainId="(\d+)"',k).group(1)
    meth=re.search(r'method="([^"]+)"',k).group(1)
    print(f"{d/60:8.2f}/s  chain {chain:6} {meth}")
    tot+=d
print(f"total rpc req/s = {tot/60:.2f}")
PY
```

The `test` environment uses
`cfg-api-v4-test-eu-pr-20261116-02-indexer-8d47878bf-49js7` and port 18081.

### 4.2 Read the discovery manifest

```sh
curl -s localhost:18080/discovery -o /tmp/discovery.json
```

The manifest holds `selectedChainIds` and the per-chain contracts.

### 4.3 Read the logs

```sh
kubectl --kubeconfig ~/.kube/alpha.yaml -n cfg-api logs \
  cfg-api-v4-main-eu-pr-20261116-01-indexer-7fd6f46687-zqjps --tail=8000 \
  | grep -iE "getLogs|eth_|RPC|request stat|bloom|recheck"
```

### 4.4 Method names to read

- `envio_source_request_total` with labels `source`, `chainId`, `method`.
- `envio_source_request_seconds_total` for time.
- `envio_progress_block`, `envio_source_known_height`, `envio_progress_ready`.
- `envio_indexing_idle_seconds`, `envio_indexing_source_waiting_seconds`,
  `envio_indexing_source_rate_limited_seconds`.
- `envio_indexing_partitions`, `envio_indexing_addresses`.
- `envio_fetching_block_range_total`, `envio_fetching_block_range_size`.

## 5. Mechanism in code

- `fetch_selection_logs` sends one `eth_getLogs` for each selection over the
  page range: `packages/cli/src/evm_rpc_source/mod.rs:1010`.
- `request_all` keeps the requests separate and joins them:
  `packages/cli/src/evm_rpc_source/logs.rs:108`.
- `log_filter` builds the filter. An empty topics list and an empty address list
  make the read unfiltered: `packages/cli/src/evm_rpc_source/logs.rs:66`.
- `request_block_logs` already reads one block unfiltered:
  `packages/cli/src/evm_rpc_source/logs.rs:143`.
- `recheck_block_unfiltered` reads one block once unfiltered and picks each
  selection's logs locally: `packages/cli/src/evm_rpc_source/mod.rs:1289`.
- `is_answer_too_large` names the size failure:
  `packages/cli/src/evm_rpc_source/logs.rs:98`.
- The local match is `LogMatcher::new(...).matches(...)`, used by the recheck at
  `packages/cli/src/evm_rpc_source/mod.rs:1150`.
- Headers for the checked blocks are read fresh on each page:
  `packages/cli/src/evm_rpc_source/enrich.rs:256` and
  `packages/cli/src/evm_rpc_source/mod.rs:826`.
- `blocks_to_check` and `HEAD_CHECK_DISTANCE`:
  `packages/cli/src/evm_rpc_source/head_checks.rs:43` and
  `packages/cli/src/evm_rpc_source/head_checks.rs:50`.
- The client sends one HTTP request for each call, with a semaphore for
  concurrency. There is no JSON-RPC batch:
  `packages/cli/src/evm_rpc_source/client.rs:165`.

## 6. Proposed change (primary)

Read the page range once unfiltered for all selections. Match each selection
locally. Keep the per-selection read as the fallback when the unfiltered answer
is too large.

Shape:

1. Build the page filter with no topics and no addresses.
2. Send one request.
3. On success, pick each selection's logs out of the answer with
   `matches_log_address_and_topics`.
4. On a size failure (`is_answer_too_large`), read again the way the page does
   today, one request for each selection.

Effect on this fleet: a page costs 1 range request instead of S. At the head,
where the page holds no matching logs, 1 request replaces S. This removes most
of the 86% share.

### 6.1 Invariants to keep

- A selection's logs are the same set as the filtered read returns. The local
  matcher must agree with the provider's filter for each case. The repo already
  holds this guarantee as a test: commit `586907188` added
  `the_local_pick_agrees_with_the_filter_a_request_carries`
  (`packages/cli/src/evm_rpc_source/logs.rs:335`), with the `filter_returns`
  helper (`packages/cli/src/evm_rpc_source/logs.rs:214`). The collapse can lean
  on that test.
- One request is one replica's view. All selections then come from one answer.
  This is equal to the current behavior or better for a fork.
- A failed unfiltered read falls back. The page must not fail for size alone.

### 6.2 Acceptance and tests

- A failing reproduction first: a quiet head page with several selections must
  cost one `getLogs` request, not one per selection.
- A reproduction with matching logs on the page: each selection receives its
  logs.
- An oversized unfiltered answer: the page falls back to the per-selection
  reads and still succeeds.
- The recheck path keeps its own collapse.

## 7. Secondary items

- Header reads, 7.5% of main requests. `blocks_to_check` reads one header for
  each checked block on each page. Two partitions read them independently.
  Options: reuse a block's header while its hash is unchanged, and read the head
  once for each chain. Reuse weakens the lagging-replica check, so it needs care.
- `eth_blockNumber`, 3.9%. The height poll runs for each partition.
- Chain 56 still rechecks at 4.5/s. Those blocks have a set bloom that matches a
  selection, so the recheck is correct.
- JSON-RPC batch changes round trips, not method credits. Low value.

## 8. Risks

- A busy range returns every log, and a result cap can follow. The fallback
  bounds the cost to one wasted request for each busy page.
- A page that holds many logs for other contracts returns more bytes than the
  filtered reads. This is a bandwidth cost, not a request cost.
- The unfiltered read hides a provider that filters badly. The local match is
  then the only filter, so the matcher tests must be complete.

## 9. Measurement plan

1. Capture the before numbers with section 4.1. Record `eth_getLogs`/s and the
   total/s for main and test.
2. Apply the change.
3. Capture the after numbers the same way.
4. Confirm: `eth_getLogs`/s falls toward `pages/s`; the total falls toward the
   header and height-poll rates; the event rate and `envio_progress_block` do
   not change; `recheck` stays small.
5. Watch `envio_source_request_seconds_total` for `eth_getLogs`, in case a
   larger answer costs more time.

## 10. Limits of this investigation

- I could not read the eRPC metrics. The `:4001` proxy hung. eRPC fan-out and
  retry can multiply the upstream count beyond the envio numbers. The upstream
  CU is at least the 1192 req/s that envio reports.
- The selection count for each partition is not measured directly. The
  `getLogs` to `getBlockByNumber` ratio gives an estimate only.
- The sample is one 60 s window on one pod for each environment.

## 11. Review checklist for other agents

- Confirm the method split matches your own sample. Use section 4.
- Confirm the claim "one request per selection per page" in the code. Read
  `fetch_selection_logs` and `request_all`.
- Challenge the fallback rule. State the case where an unfiltered range read is
  worse than the per-selection reads.
- Challenge the local matcher. Name a filter case the matcher can fail.
- Check the fork argument for one shared answer.
- State the effect on the recheck path and on the `Emitters::Any` selections,
  which already read unfiltered.
