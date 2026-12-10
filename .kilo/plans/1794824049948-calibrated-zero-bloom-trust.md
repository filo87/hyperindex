# Calibrated zero-bloom trust for RPC head rechecks

Goal: on chains that fill `logsBloom`, stop rechecking empty head blocks. Today every checked block with a zero bloom gets one unfiltered `eth_getLogs({blockHash})` (after #1828). Target: zero recheck reads for empty blocks once the source has proof the chain fills blooms.

Ship: commits on fork `main` (filo87), so they join PR #1828. Update PR body at the end (needs user consent, ASD-STE100).

## Step 0: restore working tree (blocker)

- `packages/cli/src/evm_rpc_source/mod.rs` `recheck_block_unfiltered`: the by-number size fallback is reverted (left over from an aborted repro run). Put back the arm:
  `Err(error) if logs::is_answer_too_large(&error) => self.recheck_selections_filtered(query, block, hash, selections).await`
  with its comment.
- Keep the uncommitted test `falls back to per-selection reads when the unfiltered by-number read is too large` + `RefusedHashReadsWithOversizedByNumber` fault.
- Prove repro: with arm removed the new test times out; with arm it passes. Rebuild addon each time (CLAUDE.md commands).
- Commit as its own commit ("Fall back to per-selection reads when the unfiltered by-number read is too large"), reply on CodeRabbit thread `PRRT_kwDOL_-iYc6355US` (text needs consent).
- Note: local HEAD has merge `c823f6800` of upstream main; push as-is.

## Design

Per-source state on `EvmRpcClient` (beside `answered_block_hash_read`): `zero_bloom_trust: AtomicU8` with `Unknown` (start), `Trusted`, `Distrusted` (sticky). Fallback RPC = own client = own calibration. Restart resets to `Unknown`.

Evidence, per checked block with a parsed header bloom (missing bloom = no evidence, always "says nothing"):
- Proof: block has >=1 log in any selection's range answer AND bloom non-zero. `Unknown -> Trusted` (compare_exchange, never overrides `Distrusted`).
- Disproof: block has >=1 log (range answer or recheck result) AND bloom zero. `-> Distrusted`, WARN once per source ("RPC serves an all-zero logsBloom for a block with logs; empty head blocks are asked again"), fields `blockNumber`.

Order inside `recheck_head_blocks`:
1. Read evidence from range logs + headers, update state.
2. Build plan with `trust_zero_bloom = state == Trusted`.
3. Run rechecks; then scan recheck results for disproof (pre-proof zero-bloom blocks that returned logs).

`head_checks::blocks_to_recheck(..., trust_zero_bloom: bool)`: zero bloom + trusted -> `continue` (skip). Zero bloom + not trusted -> `BloomSaysNothing` as today. Non-zero bloom path unchanged (lagging-replica protection for blocks whose bloom matches stays).

Pure helper in `head_checks.rs`: `zero_bloom_evidence(checked, blocks_with_logs: &HashSet<u64>, headers) -> Option<ZeroBloomEvidence>` returning `Proof`/`Disproof` (disproof wins). Unit-testable, no atomics.

Module doc `head_checks.rs`: add paragraph: trust is earned per source; accepted risk = a chain that fills blooms but serves a stale zero bloom at the head, together with a lagging replica's `[]`, loses the event; disproof only fires when logs are seen at a zero-bloom block.

## Tasks

1. Step 0.
2. Failing repro first (`RpcHeadBlockChecks_test.res`, many-selection scenario): quiet head after backfill event at block 3 -> assert head has no `getLogs block` calls. Watch it fail (today: 3 unfiltered reads).
3. Mock: add fault `ZeroBlooms` — `eth_getBlockByNumber` returns `logsBloom` all zero (header method at line ~267; build zero bloom instead of `rpcBlock` bloom). Optionally `ZeroBloomsFrom({block})` for disproof-after-proof case.
4. Rust: `head_checks.rs` helper + `blocks_to_recheck` flag + unit tests (single assert each): proof, disproof, disproof beats proof, missing bloom no evidence, trusted skips zero bloom, untrusted keeps `BloomSaysNothing`.
5. Rust: `mod.rs` state, evidence before plan, disproof after rechecks, WARN once.
6. Update existing expectations that relied on zero-bloom rechecks after proof exists (backfill block 3 gives proof):
   - "reads every head block's header…": drop `getLogs block 24 filtered`.
   - "keeps an event a lagging replica answers as empty…": drop block 21 entries.
   - many-selection quiet-chain test (#1828): now expects `[]`; LaggingReplica/too-large/by-number tests use empty blocks 22–24 -> move their faults onto blocks with logs or run under `ZeroBlooms`, keep their intent.
   - Re-check every `getLogs block` / `getLogs N-N` assertion in the file.
7. New tests:
   - no proof yet (`ZeroBlooms` whole run): empty head blocks still rechecked (one unfiltered each).
   - disproof: honest backfill (proof), head `ZeroBloomsFrom(21)` + event at 22 returned by range -> one WARN, later empty blocks rechecked again.
   - lagging replica on block with event (non-zero bloom) still recovered after proof.
8. `head_checks` docs note; PR body update draft (consent).

## Validation

- `cd packages/cli && cargo test -p envio --lib head_checks evm_rpc_source && cargo clippy -p envio --lib && cargo fmt --check`
- Rebuild/stage addon (CLAUDE.md).
- `cd packages/envio-tests && pnpm rescript && pnpm vitest run test/RpcHeadBlockChecks_test.res.mjs`
- Also `test/lib_tests/EvmRpcClient_test.res.mjs`, `test/RpcSourceContract_test.res.mjs` (HyperSync-token failures elsewhere are pre-existing).
- Lint: `node --experimental-strip-types scripts/lint-inputs.ts` (local Node 22.13 can't run `pnpm lint`).

## Out of scope

Header-first query order, `HEAD_CHECK_DISTANCE` per chain, grouping selections into one range filter.

## Open questions

1. Escape hatch (env var to force distrust) for chains with stale head blooms? Default: none.
2. Proof needs one block or K blocks? Default: one.
