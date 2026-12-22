# Mesh FV – Failure Debug Log (2026-11-29 → 2026-12-01)

Root causes, fixes and impact for every JasperGold failure debugged in this period.
All fixes were checked with `slang`. **JasperGold re-runs are still pending** for every item marked ⏳.

| # | FSDB | Failing assert (short) | Block | Root cause (one line) | Fix file | Status |
|---|------|------------------------|-------|-----------------------|----------|--------|
| 1 | `D1_egresss.fsdb` | D1 col0 row1 egress `fwd_prog` | `mesh_ring` | InjAS reserve-req from sink-edge (row0, UP) dropped → token lost | `mesh/sva/mesh_ring.sv` | ⏳ |
| 2 | `D2_csb_failure_safety.fsdb` | D2 SCRS hop1 `csb_fwd_prog_safety` | `crs_csb` | CSB FIFO (depth 12) overflowed; credits allow ~24 per side | `mesh/sva/mesh_top.sv`, `cms/crs_csb.sv` | ⏳ |
| 3 | `Domain1_egr.fsdb` | D1 col0 row1 egress `fwd_prog` (after #1) | `mesh_ring` | InjAS reserve-req from acking-edge (row0, DN) dropped → token lost | `mesh/sva/mesh_ring.sv` | ⏳ |
| 4 | `D2_slot_msg_eve_out.fsdb` | D2 SCMS hop0 egress FIFO[1] slot check | `crs_csb`, `cms_tgr` | Credit return always sent to TA with 0 credits (`&&` bug) + wrong `dst` match | `cms/crs_csb.sv`, `cms/cms_tgr.sv` | ⏳ |
| 5 | `D2_ta_failure.fsdb` | D2 SCMS hop0 TA `ta_fwd_prog_safety` | `cms_ta` | Output reg captured pre-pop FIFO head → msg duplicated, symb msg lost | `cms/cms_ta.sv` | ⏳ |
| 6 | `D2_egr_idx4.fsdb` | D2 SCMS hop0 egress FIFO[4] slot check | `crs_top` | SCRS ACKs a *passing* ring msg when its own egress colloc wins the CSB mux → msg dropped | `cms/crs_top.sv` | ⏳ |
| 7 | `D2_egr_idx5.fsdb` | D2 SCMS hop0 egress FIFO[5] slot check | `crs_top` | Same as #6 (UP/DSC direction, dropped at hop6) | `cms/crs_top.sv` (same fix as #6) | ⏳ |
| 8 | `D1_csb_r2.fsdb` | D1 col0 row2 CSB `csb_fwd_prog_safety` | `crs_csb`, `cms_tgr`, `cms_ta` | Credit return counted credits that were already in flight → accumulator underflow → over-return → FIFO overflow | `cms/crs_csb.sv`, `cms/cms_tgr.sv`, `cms/cms_ta.sv` | ⏳ |
| 9 | `D1_R1_C1_EGR.fsdb` (+ D3 col6 row1) | D1 col1 row1 egress colloc-UP FIFO slot check | `asf` | Every D1–D2 ASF assumed source col 0 (every D3–D2 ASF assumed col 5) → col1/col6 never get ASF credits back | `mesh/sva/asf.sv`, `mesh/sva/mesh_top.sv` | ⏳ |
| 10 | `Dom1_ta_r1.fsdb` | D1 col0 row1 TA `ta_fwd_prog_safety` (sweep[118]) | `injection_anti_starvation` | Colloc-path grants reset the shared starvation counter, so vring starvation of the TA is never detected | `common/injection_anti_starvation.sv` | ⏳ |
| 11 | – (regression: covers bounded) | TA `COV_symb_msg_entered_ta` + 4 `COV_symb_presented_*` | `cms_ta` (checker) | Covers gated by `symb_msg_in` → need a 2nd copy of the unique symb msg → unreachable, but not provable → bounded | `cms/cms_ta.sv` | ⏳ |
| 12a | – (regression: covers bounded) | TA `COV_ta_*_presented`, `COV_*_nexthop_*`, `COV_symb_presented_tagged_*` | `cms_ta` (checker) | `MY_COLUMN != 0` guard is wrong: the accepting port depends on which side the ASF is on, not on the column; tagged covers were instantiated on a side that can never see that tag | `cms/cms_ta.sv` | ⏳ |
| 12b | – (regression: covers bounded) | TGR `COV_tgr_all_buffers_congested` | `cms_egress`, `crs_egress`, `cms_tgr` | Cover needs more messages than the TGR credit budget allows; only reachable at D2 hops 0/3 because egress skipped credit checks for ids 0/3 (a D1/D3 bufferless-row rule applied to D2) | `cms/cms_egress.sv`, `cms/crs_egress.sv`, `cms/cms_tgr.sv` | ⏳ |
| 12c | – (regression: covers bounded) | D2 TA `COV_ta_credit_returned` | `crs_csb`, `cms_tgr`, `cms_ta` | D2 TA credits never return: CSB keys the return on `src_row`, TGR on `ta_row` (neither is the TA's hop), and the D2 TA ignores TGR-sourced returns | `cms/crs_csb.sv`, `cms/cms_tgr.sv`, `cms/cms_ta.sv` | ⏳ |
| 13 | – (probe covers `COV_d1_ta_*`) | D1 col0 TA: credits for rows 0/2/3 never come back | `cms_ta`, `crs_csb` | D1 TA counts only `src==TGR` returns but its destinations are a CSB (row 2) and bufferless CRS (rows 0/3); the CSB also addressed the return by `src_row` | `cms/cms_ta.sv`, `cms/crs_csb.sv` | ⏳ |
| 14 | – (regression: 8 undetermined, 3 unreachable covers) | TA "presented" covers on the non-accepting port; `COV_d1_ta_any_tgr_return` | `cms_ta` (checker) | #12a misread the hring direction: turn traffic arrives only on the accepting port, so presented covers on the other port are illegal | `cms/cms_ta.sv` | ⏳ |
| 15 | `C0R1_egr_fifo_eve_out.fsdb` | D1 col0 row1 egress colloc-DN FIFO slot[1] `AST_slot_msg_in_eventually_out` | `cms_tgr` | TGR colloc-right FIFO (depth 4) overflowed: credits allow up to 7 msgs; the overflow dropped the egress's colloc msg, so its colloc credit never returned | `cms/cms_tgr.sv` (superseded by #16) | ⏳ |
| **16** | – (**MAJOR CHANGE**; TGR buffer-full covers hit in ~5 cycles) | TGR `COV_*_after_noncolloc_buffer_full`, all TGR/TA depths | `cms_tgr`, `mesh_top` | `fifo_full[MY_COLUMN]` was undriven (free input → `\|fifo_full` covers trivially hit); TGR depth was a per-domain guess inside `cms_tgr` instead of the per-instance credit budget; ASF-column FIFOs were dead state; D3 TA depth 12 had no basis | `cms/cms_tgr.sv`, `mesh/sva/mesh_top.sv` | ⏳ |
| 17 | – (regression after #1–#16: 19 bounded covers) | TGR `COV_*_valid_out_after_colloc_buffer_full` / `_noncolloc_buffer_full` (D1 col0, D2 hops 0/3/4/7) | `cms_tgr` (checker) | 11 can never be hit: the credits that can reach the FIFO are fewer than its depth (or than depth + the outgoing message). 8 (D2 colloc) are reachable but need all 21 credits in one FIFO, far deeper than the bound reached. The tool cannot prove the cross-module credit invariant, so all show as bounded | none (analysis only) | analysis |
| 18a | – (follow-up to #17) | TGR FIFO map: FIFOs, depths, contents per TGR | `cms_tgr` | Every TGR has 4 FIFOs (2 colloc + 2 per-column). Depth = largest credit pool of any one FIFO (D1 col0 8, D1 col1/D3 2, D2 21). In 8 TGRs one per-column FIFO is never written (dead state), including four 21-deep D2 FIFOs | none (analysis only) | analysis |
| 18b | – (follow-up to 18a) | CSB FIFO map: FIFOs, depths, contents per CSB | `crs_csb` | 5 CSBs (D1 col0 row2 depth 10, D2 hops 1/2/5/6 depth 24), 2 FIFOs each (one per local agent, chosen by `src_agt`); no per-column FIFO because a CSB is a pure sink; no dead FIFOs; depth = full credit pool | none (analysis only) | analysis |
| 18c | – (follow-up to 18b) | TA FIFO map: FIFOs, depths, contents per TA | `cms_ta` | One FIFO per destination row/hop except own (3 in D1/D3, 7 in D2), all depth 4 = `MAX_TA_CREDITS_PER_TGR` (one feeding TGR, credits not per row). D1 col1, D3 col5 and D3 col6 TAs never receive traffic: 9 dead FIFOs (36 entries) | none (analysis only) | analysis |
| 18d | – (follow-up to 18c) | Egress FIFO map: FIFOs, depths, contents per SCMS / CRS egress | `cms_egress`, `crs_egress` | One FIFO per routing row (`ta_row` / `dst_row`) except own + 2 colloc FIFOs split by agent (5 in D1/D3, 9 in D2), all depth 2 (egress is back-pressured by `ASM_ready_*`, total occupancy ≤ 2). D1 col1, D3 col5, D3 col6 SCMS per-row FIFOs never written: 9 dead FIFOs (18 entries) | none (analysis only) | analysis |
| 18e | – (follow-up to 18a–18d) | Depth table: every FIFO of TGR / TA / egress / CSB per domain, current vs calculated vs expected | all | Only the TGR has a mismatch: one depth for colloc and per-column although their credit pools differ (D1 col0 7 vs 8, D2 21 vs 16) | none (analysis only) | analysis |
| **18f** | – (follow-up to 18e; 11 never-hit TGR covers from #17) | TGR `COV_*_buffer_full` (D1 col0, D2 hops 0/3/4/7) | `cms_tgr`, `cms_top`, `mesh_top` | Colloc and per-column TGR FIFOs shared `TGR_BUFFER_DEPTH`, so the kind with the smaller credit pool could never fill. New parameter `TGR_COLLOC_BUFFER_DEPTH`; D1 col0 colloc 8 → 7, D2 per-column 21 → 16 | `cms/cms_tgr.sv`, `cms/cms_top.sv`, `mesh/sva/mesh_top.sv` | ⏳ |
| 18g | – (follow-up to 18f) | TGR `COV_left_valid_out_after_noncolloc_buffer_full` (D1 col0) | `cms_tgr` (checker) | Unreachable for any depth: at col0 the left output is colloc-left only, so it needs FIFO[3] full (8) + 1 colloc message = 9 > 8 credits. Cover now generated only in D2 | `cms/cms_tgr.sv` | ⏳ |
| 19 | – (follow-up to 18f) | TGR `COV_right/left_valid_out_after_colloc_buffer_full` (D1 col0) | `cms_tgr` (checker) | Unreachable at depth 7 although 7 credits exist: colloc FIFO drains 1/cycle and never stalls (`right/left_ready_in` always 1 at col0), arrivals ≤ 2/cycle with only ~3 dual-write cycles → peak occupancy 6 (right) / 5 (left) < 7 | – (analysis only) | ⏳ |
| 20 | – (spec review vs HAS) | InjAS (all msg vring InjAS with coloc) | `injection_anti_starvation` | One shared counter for ring + coloc: 1 starved cycle on each path adds up (coloc at T, ring at T+1 → 2). HAS requires 2 counters per TX direction (ring, coloc) feeding one token FSM. D2/D3 follow-up: 84 unreachable InjAS preconditions (hring ends, credit rings that never starve/grab), all legal, guarded | `common/injection_anti_starvation.sv`, `cms/cms_top.sv`, `cms/crs_top.sv` | ⏳ |
| 20a | – (D1 regression after #20: 118 unreachable preconditions + 4 unreachable covers) | InjAS asserts' `precondition1`, `COV_injas_both_at_th` / `_grab_both_starved` | `injection_anti_starvation` (checker) | Asserts were instantiated on every InjAS, incl. paths that never inject / starve / grab (coloc tied 0, half-ring ends, credit rings with empty upstream). Ring and coloc starvation are exclusive per cycle, so both-at-threshold is impossible | `common/injection_anti_starvation.sv`, `cms/cms_top.sv`, `cms/crs_top.sv`, `cms/crs_bufferless.sv` | ⏳ |
| 21 | – (depth review, follow-up to 18b/18e) | CSB depth (D1 col0 row2, D2 SCRS) | `crs_csb`, `mesh_top` | Own-egress colloc credit is split per direction and each direction maps to one CSB FIFO (up/agt0 → right, dn/agt1 → left), so only 1 own credit per FIFO: D2 24 → 23, D1 10 → 9. No CSB full cover existed: added | `mesh/sva/mesh_top.sv`, `cms/crs_csb.sv` | ⏳ |

---

## 1. D1 egress forward-progress – InjAS token lost (sink edge)

**FSDB:** `mesh/scripts/D1_egresss.fsdb` (0–1040 ns)

**Failing assert**
```
mesh_top.D1_SCMS_COL[0].D1_SCMS_ROW[1].D1_SCMS_ROW_1.scms_d1_inst.cms_egress_inst
  .gen_d1_col0_fwd_prog.gen_egress_fwd_prog_sweep[100].gen_dst_col0[0]
  .egress_fwd_prog_safety_loc.ASR_SAFETY_count_must_not_cross_max      (MAX_COUNT = 100)
```

**What happened**
1. The egress at col0 row1 is blocked on the UP vring (`vring_up_ready_in = 0`): rows 2/3 keep the ring full.
2. Row1 InjAS grabs the token. The reserved slot arrives at t=180, but the **TA** wins it instead of the egress.
3. At t=190 the row0 bufferless CRS (UP **sink edge**) grabs the token because its colloc path is starved.
4. `mesh_ring` only propagated *interior* request bits, so row0's request was dropped. No ack ever arrives, `flag_token_grabbed` stays 1 and **the token is lost**. Row1 can never reserve again.

**Root cause:** `mesh_ring.sv` `g_injas_req_shift` did not forward requests raised at bit 0 of each half (the sink-edge hop).

**Fix:** `mesh/sva/mesh_ring.sv`, block `g_injas_req_shift`
```verilog
injas_reserve_req_dir1 <= {(dir1[N-2:1] | req_in[N-2:1]),   req_in[0], 1'b0};
injas_reserve_req_dir2 <= {(dir2[N-2:1] | req_in[2N-2:N+1]), req_in[N], 1'b0};
```

**Impact**
- A sink-edge node can reserve and get acked, so the token is released and keeps circulating.
- This applies to every `mesh_ring` instance (D1 vring and the D12/D32 hrings).
- Item #3 then showed that the *opposite* edge (the acking edge) had the same gap.

---

## 2. D2 SCRS CSB forward-progress – CSB FIFO overflow

**FSDB:** `mesh/scripts/D2_csb_failure_safety.fsdb` (0–460 ns)

**Failing assert**
```
mesh_top.D2_ECRS_COLUMNS[0].D2_ECRS_ROWS[0].ecrs_inst.crs_sb_inst
  .csb_fwd_prog_safety.ASR_SAFETY_count_must_not_cross_max            (MAX_COUNT = 12, hop 1, col 3)
```

**What happened**
1. The left CSB FIFO (`agt1_drop` side) received 2 writes per cycle and drained 1 per cycle. It was full at t=140.
2. A dual write then overwrote slot 11, which held the symbolic message (`src_agt=1, src_row=6, src_col=3, dst_row=1, dst_col=3`).
3. The pointers wrapped, the FIFO showed empty at t=160, and the symbolic message was gone.

**Root cause**
- The CSB applies no backpressure: `up/dn_ready_out` only checks the address.
- Credits are not split per left/right side, so one side can receive about **24** credited messages, but the FIFO was hard-coded to **12** for D2.

**Fix:** credit numbers kept unchanged; the depth is now sized from the credit budget.
- `mesh/sva/mesh_top.sv`, just before the `D2_ECRS_COLUMNS` generate:
  ```verilog
  localparam int D2_NUM_SCRS_HOPS    = NUM_ROWS_IN_D2*NUM_CRS;
  localparam int D2_NUM_SCMS_HOPS    = NUM_FULL_RING - D2_NUM_SCRS_HOPS;
  localparam int D2_CSB_BUFFER_DEPTH =
       D2_NUM_SCMS_HOPS*(MAX_TGR_CREDITS_PER_EGRESS + MAX_CSB_CREDITS_PER_TA)  // SCMS egress + TA
     + (D2_NUM_SCRS_HOPS-1)*MAX_CSB_CREDITS_PER_EGRESS                         // other SCRS egress
     + 2*(MAX_CSB_CREDITS_PER_EGRESS >> 1);                                    // colloc up + dn
  ```
  D2 `crs_top` now gets `.CSB_BUFFER_DEPTH (D2_CSB_BUFFER_DEPTH)`.
- `cms/crs_csb.sv`: the hard-coded 12 is removed; `CSB_BUFFER_DEPTH_EFF = CSB_BUFFER_DEPTH`.

**Impact**
- Each D2 CSB side is now **24** deep (4×(2+2) + 3×2 + 2) for all four D2 SCRS (hops 1, 2, 5, 6).
- The depth scales automatically if credit parameters change.
- The `csb_fwd_prog_safety` limit scales with it (MAX_COUNT = 24).
- D1/D3 CSB depths are unchanged.
- The bigger FIFO makes the formal state space larger.

---

## 3. D1 egress forward-progress – InjAS token lost (acking edge)

**FSDB:** `mesh/scripts/Domain1_egr.fsdb` (0–1040 ns), captured **after fix #1**

**Failing assert**
```
mesh_top.D1_SCMS_COL[0].D1_SCMS_ROW[1].D1_SCMS_ROW_1.scms_d1_inst.cms_egress_inst
  .gen_d1_col0_fwd_prog.gen_egress_fwd_prog_sweep[100].gen_dst_col0[0]
  .egress_fwd_prog_safety_loc.ASR_SAFETY_count_must_not_cross_max      (MAX_COUNT = 100)
```

**What happened**
1. The symbolic message (c0r1 → c0r0, UP) waits from t=30. The UP ring is full, so `up_ready_in = 0` until t=1030.
2. Row1 grabs the token. The reserved slot arrives at t=200, and again the **TA** wins it.
3. At t=220 the row0 bufferless CRS grabs the token for **DN** colloc starvation. In DN, row0 is the **acking edge** itself.
4. Its request lands on `req_in[2N-1]` (bit 7), which is not in the shift path, so it is dropped.
5. Nobody acks: the token vector drops to `00000000` at t=230 and never recovers, and `flag_token_grabbed` stays stuck at 1.
6. Row1 can never reserve again, so the count reaches 100.

**Root cause:** `mesh_ring` dropped requests raised by the acking edge of each half (`req_in[N-1]`, `req_in[2N-1]`). Fix #1 only covered the sink edge.

**Fix:** `mesh/sva/mesh_ring.sv`, block `g_injas_req_shift` (self-ack loopback)
```verilog
// An acking edge's own request loops back to itself so it self-acks (else the token is lost).
injas_reserve_req_dir1 <= {...} | ({{(N-1){1'b0}}, req_in[N-1]}  << (N-1));
injas_reserve_req_dir2 <= {...} | ({{(N-1){1'b0}}, req_in[2N-1]} << (N-1));
```

**Impact**
- The edge InjAS (`IS_EDGE_CMS = 1`) sees its own request, acks it, and the bubble makes one lap; the token is then released.
- No change to the InjAS module.
- Cost: a one-lap bubble (about 8 cycles) during which other nodes cannot inject.
- Applies to all `mesh_ring` instances.
- Secondary issue, **not fixed**: the reserved slot can still go to the TA instead of the starved egress.

---

## 4. D2 egress slot check – credits returned to the wrong destination

**FSDB:** `mesh/scripts/D2_slot_msg_eve_out.fsdb` (0–110 ns)

**Failing assert**
```
mesh_top.D1_SIDE_D2_SCMS_COL[2].D1_SIDE_D2_SCMS_ROW[0].scms_d2_inst.cms_egress_inst
  .genblk1[1].genblk1.egress_fifo_per_diff_dst.gen_slot_chk.gen_slot[0]
  .AST_slot_msg_in_eventually_out                     (hop0 SCMS → dst hop 1, slot 0)
```

**What happened**
1. Two messages to hop 1 are sent, so the hop-1 credit counter goes 2 → 0.
2. A new message is written into slot 0 at t=40.
3. The hop-1 CSB drains the messages and returns credits at t=60 as `dst = TA, num_credits = 0`.
4. Hop 0 routes that return to its TA, so the egress counter stays 0 forever and slot 0 never drains.

**Root cause (two bugs)**
- **A.** `final_return_req_* = {2{|req}} && {ae_req, ta_req}`. The logical `&&` gives 1 bit, which becomes `2'b01`, so the TA slot is always picked with `num_credits = csb2ta_credits_acc = 0`.
- **B.** The accumulator decrement and the request-clear only matched one egress type:
  - `crs_csb` matched only `dst == CRS_EGRESS` and missed returns to SCMS hops (`CMS_EGRESS`);
  - `cms_tgr` matched only `CMS_EGRESS` and missed returns to SCRS hops (`CRS_EGRESS`).
  - Once A is fixed, those credits would be re-sent forever.

**Fix:** `cms/crs_csb.sv` and `cms/cms_tgr.sv`, up and dn paths
```verilog
wire [1:0] final_return_req_up = {2{|return_row_req_up}} & {ae_req[...], ta_req[...]};   // && → &
// egress accumulator decrement + egress return-req clear:
(… .dst == CRS_EGRESS)  /  (… .dst == CMS_EGRESS)   →   (… .dst != TA)
```

**Impact**
- Egress credits now return to the egress with the correct count and are subtracted exactly once.
- `cms_tgr` is shared with D1, so D1 egress credit returns are fixed too.
- More traffic now flows in formal, which exposed #6/#7.

---

## 5. D2 TA forward-progress – duplicated / lost message in TA

**FSDB:** `mesh/scripts/D2_ta_failure.fsdb` (0–1730 ns)

**Failing assert**
```
mesh_top.D1_SIDE_D2_SCMS_COL[2].D1_SIDE_D2_SCMS_ROW[0].scms_d2_inst.cms_ta_inst
  .genblk4.gen_ta_fwd_prog_sweep[100].ta_fwd_prog_safety
  .ASR_SAFETY_count_must_not_cross_max                (MAX_COUNT = 100)
```

**What happened** (TA FIFO for dst row 1: `mem[0] = A`, `mem[1] = SYMB`)

| t | Event |
|---|-------|
| 80 | Grant: `dn_msg_out ← A` |
| 100 | Ring accepts A, so the FIFO **pops** A. In the **same cycle** the FIFO is granted again: `dn_msg_out ← fifo_rd_data`, which is still **A** (`rd_ptr` has not moved yet). |
| 180 | A is sent a **second time**; the FIFO pops **SYMB**, which is never sent. |
| → | `symb_msg_out` never fires, so the count overflows. |

**Root cause:** the TA output register captured the pre-pop FIFO head (`fifo_rd_data`). When a pop and a re-grant happen in the same cycle, it copies the stale head.

**Fix:** `cms/cms_ta.sv`
```verilog
FULL_MSG__st [ROW_END_ID:ROW_START_ID] fifo_rd_data_next;               // new wire
, .rd_data_next (fifo_rd_data_next[rowid])                               // existing dual_wr_fifo port
dn_msg_out <= fifo_rd_data_next[i];    up_msg_out <= fifo_rd_data_next[i];   // was fifo_rd_data[i]
```
`rd_data_next = mem[rd_ptr_next]` is the same as `rd_data` when not popping, and the next entry when popping. This matches what `crs_egress` already does.

**Impact**
- No duplication or loss when a pop and a grant coincide.
- Behaviour is unchanged in every other cycle.
- Applies to all TAs (D1, D2, D3).

---

## 6. D2 egress slot check (FIFO[4]) – SCRS drops a passing ring message

**FSDB:** `mesh/scripts/D2_egr_idx4.fsdb` (0–60 ns), captured **after fix #4**

**Failing assert**
```
mesh_top.D1_SIDE_D2_SCMS_COL[2].D1_SIDE_D2_SCMS_ROW[0].scms_d2_inst.cms_egress_inst
  .genblk1[4].genblk1.egress_fifo_per_diff_dst.gen_slot_chk.gen_slot[1]
  .AST_slot_msg_in_eventually_out                     (hop0 SCMS → dst hop 4, slot 1)
```

**What happened** (hop0 → hop4 on the ASC ring: 0 → 1 → 2 → 3 → 4)
1. Hop 0 injects A and B (`dst_row = 4`) at t=20/30, so the hop-4 credit counter goes 2 → 0.
2. At **hop 1** and **hop 2** (SCRS), the local egress has a colloc message when A/B pass by:
   - `dn_colloc_csb_gnt = 10` (the egress wins the CSB mux);
   - the CSB accepts the egress message, so `csb_dn_ready_out = 1`;
   - that drives **`vring_dn_ready_out = 1`**, and the ring treats A and B as consumed.
3. A and B never reach hop 4, no credit is returned, and FIFO[4] is stuck.

**Root cause:** `crs_top` sent the CSB ready straight back to the ring (`vring_*_ready_out = csb_*_ready_out`) without checking which input won the CSB mux.

**Fix:** `cms/crs_top.sv`, lines 285–286 (UP) and 387 (DN)
```verilog
// Ack the ring only when the ring msg won the CSB mux; else a passing msg is dropped.
assign vring_up_ready_out = csb_up_ready_out && up_colloc_csb_gnt[0];
assign vring_dn_ready_out = csb_dn_ready_out && dn_colloc_csb_gnt[0];
```
This mirrors the egress side, which already used `gnt[1]`: `egr_*_ready_in = … || (…_egr_colloc && *_colloc_csb_gnt[1])`.

**Impact**
- Passing ring messages are never acknowledged by an SCRS they are not addressed to.
- Messages addressed to the SCRS are unchanged (`gnt[0] = 1`).
- `crs_top` is also the D1 col0 row2 CRS, so the fix applies there too.
- `crs_bufferless` was checked and is not affected: its ring ready checks only the ring message.

---

## 7. D2 egress slot check (FIFO[5]) – same root cause as #6

**FSDB:** `mesh/scripts/D2_egr_idx5.fsdb` (0–90 ns), captured **before fix #6**

**Failing assert**
```
mesh_top.D1_SIDE_D2_SCMS_COL[2].D1_SIDE_D2_SCMS_ROW[0].scms_d2_inst.cms_egress_inst
  .genblk1[5].genblk1.egress_fifo_per_diff_dst.gen_slot_chk.gen_slot[1]
  .AST_slot_msg_in_eventually_out                     (hop0 SCMS → dst hop 5, slot 1)
```

**What happened** (hop0 → hop5 on the DSC ring, `up_*` signals: 0 → 7 → 6 → 5)
1. Hop 0 injects A (t=20) and B (t=50), both with `dst_row = 5`, so the hop-5 credit counter goes 2 → 0.
2. At **hop 6** (`D2_ECRS_COLUMNS[1].D2_ECRS_ROWS[1]`), at t=40 and t=70: `up_colloc_csb_gnt = 10`, `csb_up_ready_out = 1`, `vring_up_ready_out = 1`, so A and B are dropped.
3. Hop 5's `csb2ae_credits_acc` stays 0, no credit is returned, and FIFO[5] is stuck (fails at t=80).

**Root cause / fix:** same as #6, in the UP direction. Already covered by
`vring_up_ready_out = csb_up_ready_out && up_colloc_csb_gnt[0];` No extra change is needed.

---

## 8. D1 CSB forward-progress – credits returned twice

**FSDB:** `mesh/scripts/D1_csb_r2.fsdb`, exposed after fix #4

**Failing assert**
```
mesh_top.D1_SCMS_COL[0].D1_SCMS_ROW[2].D1_SCMS_COL_0_ROW_2.ecrs_inst.crs_sb_inst
  .csb_fwd_prog_safety.ASR_SAFETY_count_must_not_cross_max          (MAX_COUNT = 10)
```

**What happened**
1. Credits for a row are collected in an accumulator (`acc`). A return packet loads `num_credits = acc[row]` and the accumulator is reduced when that return is accepted.
2. In the cycle a return is accepted, the row could already request the next return. That request read the old `acc`, which still included the credits being returned.
3. The guard against this only applied when `num_credits == acc` exactly. If one new credit arrived in the meantime, the guard did not fire and the same credits were returned again.
4. `acc[1]` and `acc[3]` underflowed to 127 at t=80. Returns of 7 credits followed, so the egresses believed they had far more credits than the CSB had space for.
5. The right CSB FIFO overflowed around t=200 and overwrote the symbolic message written at t=140.

**Root cause:** the request-clear term `&& (num_credits == acc[i])` let a row ask for a new return while its previous return was still being accepted.

**Fix:** drop that one term, so a row never requests a new return in the same cycle its previous return is accepted. One cycle later the accumulator is already reduced, so the next return carries the correct remainder.
```verilog
// before
X_return_req[i] = (|acc[i]) && !(ret.valid && ready && <dst match> && (ret.dst_rowid == i) && (ret.num_credits == acc[i]));
// after
X_return_req[i] = (|acc[i]) && !(ret.valid && ready && <dst match> && (ret.dst_rowid == i));
```

| File | Line | Signal |
|------|------|--------|
| `cms/crs_csb.sv` | 210 | `csb2ae_return_req_up[i]` |
| `cms/crs_csb.sv` | 211 | `csb2ta_return_req_up[i]` |
| `cms/crs_csb.sv` | 293 | `csb2ae_return_req_dn[i]` |
| `cms/crs_csb.sv` | 294 | `csb2ta_return_req_dn[i]` |
| `cms/cms_tgr.sv` | 497 | `tgr2ae_return_req_up[i]` |
| `cms/cms_tgr.sv` | 498 | `tgr2ta_return_req_up[i]` |
| `cms/cms_tgr.sv` | 581 | `tgr2ae_return_req_dn[i]` |
| `cms/cms_tgr.sv` | 582 | `tgr2ta_return_req_dn[i]` |
| `cms/cms_ta.sv` | 356 | `ta2tgr_return_req_left[i]` (match is on `dst_colid == i`) |
| `cms/cms_ta.sv` | 415 | `ta2tgr_return_req_right[i]` (match is on `dst_colid == i`) |

**Why it is safe**
- The blocking condition is now exactly the condition that decrements the accumulator, so a request is only blocked in the cycle its own return is subtracted.
- No new signals; accumulator and return-register logic are unchanged.
- Cost: a one-cycle gap between two back-to-back returns to the same row/column. Returns to other destinations are not delayed.
- A larger "owed credits" rewrite was tried first and reverted because it changed too much logic.

---

## 9. D1 col1 / D3 col6 egress colloc slot check – ASF never returns credits

**FSDB:** `mesh/scripts/D1_R1_C1_EGR.fsdb` (0–80 ns). The D3 col6 row1 failure has the same root cause.
Also `mesh/scripts/D1_R1_tgr.fsdb` (`D1_SCMS_COL[1]...cms_tgr_inst.symb_msg_will_eventually_get_out_of_tgr`): same root cause. That run did not include this fix (the col1 ASF output at t=60 has `hop_src = 1`, but `asf2tgr_credits_acc` stays 0).

**Failing assert**
```
mesh_top.D1_SCMS_COL[1].D1_SCMS_ROW[1].D1_SCMS_ROW_1.scms_d1_inst.cms_egress_inst
  .genblk1[1].genblk1.egress_fifo_per_colloc_up_dst.gen_slot_chk.gen_slot[0]
  .AST_slot_msg_in_eventually_out
```

**What happened**
1. D1 col1 has no vring, so every egress message is colloc: it goes straight into the node's own TGR. Here the messages target `dst_col=3` (D2), so the TGR must send them through the ASF, which costs one ASF credit (the TGR starts with 2).
2. The egress colloc credit (1 per direction) comes back only when the **TGR forwards** the message onto the hring.
3. t=40 / t=60: the TGR sends two messages through the ASF, and its ASF credits go 2 → 0.
4. t=60: the ASF forwards the first message to D2 (`hop_src = 1`), but `asf2tgr_credits_acc` stays 0. No ASF credit is ever returned.
5. The next message is stuck in the TGR, so the egress colloc credit is never returned, and the egress FIFO slot 0 message (written at t=50) never leaves.
6. For comparison, the col0 ASF in the same trace counts its message (`hop_src = 0`, `acc` goes to 1 at t=70).

**Root cause:** the ASF works out which D1/D3 column it serves from its own position:
```verilog
SRC_COLID_BIAS = RIGHT ? ((MY_COL == NUM_COLS_D1) ? 'd0 : MY_COL-1) : (MY_COL+1);
```
This was written for the old topology, where one ASF per row served all D1 columns (slot `i` = column `i`). Now there is one ASF per column (`NUM_SRC_NODE = 1`, so only slot 0 exists), and every D1–D2 ASF gets `MY_COL = 2`.
- Both D1–D2 ASFs therefore serve **column 0**. The col1 ASF ignores col1 messages (`hop_src = 1`), and any return would carry `dst_colid = 0`, which the col1 TGR drops.
- The D3–D2 ASFs use `MY_COL+1 = 5`, so D3 **col6** has the same problem.

**Fix:** pass each ASF the D1/D3 column on its own ring (`EDGE_COL`). The D2-side neighbour (`MY_COL±1`) is unchanged.

| File | Line | Change |
|------|------|--------|
| `mesh/sva/asf.sv` | 19 | new `parameter EDGE_COL = 0` |
| `mesh/sva/asf.sv` | 49–52 | `IS_D12_ASF = (MY_COL == NUM_COLS_D1)`; the D1/D3-side term of `SRC_COLID_BIAS` / `DST_COLID_BIAS` uses `EDGE_COL` (was `'d0` for D12, `MY_COL+1` / `MY_COL+1` for D32) |
| `mesh/sva/mesh_top.sv` | 1285, 1313 | `ASF_D12_INTERCONNECT` right/left: `.EDGE_COL (colid)` |
| `mesh/sva/mesh_top.sv` | 2270, 2298 | `ASF_D32_INTERCONNECT` right/left: `.EDGE_COL (NUM_COLS_D1+2+(NUM_COLS_D32-1-colid))` |

```verilog
localparam SRC_COLID_BIAS = (MY_DIRECTION == RIGHT) ? (IS_D12_ASF ? EDGE_COL : (MY_COL-1)) : (IS_D12_ASF ? (MY_COL+1) : EDGE_COL);
localparam DST_COLID_BIAS = (MY_DIRECTION == RIGHT) ? (IS_D12_ASF ? (MY_COL+1) : EDGE_COL) : (IS_D12_ASF ? EDGE_COL : (MY_COL-1));
```

**Mapping (from the hring wiring)**

| Instance | Serves | Old bias | New bias |
|----------|--------|----------|----------|
| `ASF_D12_INTERCONNECT[0]` | D1 col0 | 0 | 0 (unchanged) |
| `ASF_D12_INTERCONNECT[1]` | D1 col1 | 0 | **1** |
| `ASF_D32_INTERCONNECT[0]` | D3 col6 | 5 | **6** |
| `ASF_D32_INTERCONNECT[1]` | D3 col5 | 5 | 5 (unchanged) |

`D32_HRING[colid]` holds the D3 SCMS at `_d32[NUM_COLS_D32-1-colid]`, whose `MY_COLUMN = NUM_COLS_D1+2+index`.

**Impact**
- D1 col1 and D3 col6 now get their ASF credits back. The TGR keeps forwarding, the egress colloc credit returns, and the FIFO drains.
- The `DST_COLID_BIAS` change also fixes the same assumption for TA pass-credits on the reverse direction.
- Col0 and col5 keep the same values, so their behaviour is unchanged.
- `asf.sv` compiles on its own. The full `mesh_top` build was not checked because slang hits pre-existing file-order errors.

---

## 10. D1 col0 TA forward-progress – colloc traffic hides vring starvation

**FSDB:** `mesh/scripts/Dom1_ta_r1.fsdb` (0–1780 ns)

**Failing assert**
```
mesh_top.D1_SCMS_COL[0].D1_SCMS_ROW[1].D1_SCMS_ROW_1.scms_d1_inst.cms_ta_inst
  .genblk4.gen_ta_fwd_prog_sweep[118].ta_fwd_prog_safety.ASR_SAFETY_count_must_not_cross_max
```

**What happened** (UP direction at D1 col0 row1, `INJAS_THRESHOLD = 2`, the token visits every 8 cycles)
1. t=70: the symbolic message (`dst_row = 0`, so UP) enters the TA. From t=90 `up_valid_out = 1` and credit is available, so the fwd_prog counter runs.
2. t=90 → 1270: `vring_up_ready_in = 0`, because the UP vring is full of passing traffic. InjAS should detect this within 2 cycles and take the token.
3. The same InjAS instance also watches the egress colloc path (`colloc_tgr_req` / `colloc_tgr_gnt`). Every colloc grant resets the shared counter, or blocks the grab in that cycle:

| Token at node | `injas_counter` | Colloc grant | Grab |
|---------------|-----------------|--------------|------|
| 160, 240 | 1 (reset by colloc grants at 140 / 220) | – | no |
| 320, 400, 480, 560, 640, … | 2 | same cycle | no (blocked) |
| ~1200 | 2 | none | yes |

4. The token is finally taken at 1210, and the TA injects at 1270 after about 118 cycles, so `sweep[118]` fails. The formal tool can line the colloc grants up with the token arrival indefinitely, so the wait has no limit.

**Root cause:** one starvation counter serves two requesters (vring injection and colloc into the own TGR). Progress by **either** requester resets it and blocks the token grab, so starvation of the other requester is hidden.

**Fix:** reset the counter and allow the grab block only when **no** requester is still starved.

| File | Line | Change |
|------|------|--------|
| `common/injection_anti_starvation.sv` | 40–41 | new `injas_starved` / `injas_progress` wires |
| `common/injection_anti_starvation.sv` | 47 | counter reset uses `injas_progress` |
| `common/injection_anti_starvation.sv` | 88 | `injas_reserve_req_out` uses `!injas_progress` |
| `common/injection_anti_starvation.sv` | 98 | `token_grabbed_comb` uses `!injas_progress` |

```verilog
// Progress on one path (vring / colloc) must not hide starvation on the other.
wire injas_starved  = (valid_out && !ready_in) || (colloc_tgr_req && !colloc_tgr_gnt);
wire injas_progress = ((valid_out && ready_in) || (colloc_tgr_req && colloc_tgr_gnt)) && !injas_starved;
```

**Impact**
- In this trace the counter stays at 2 while the TA is blocked. The token is grabbed at t=160 and the TA is served about one req lap plus one bubble lap later, instead of after 118 cycles.
- When nothing is starved, behaviour is unchanged.
- The module is shared by every InjAS instance (vrings, hrings, credit rings), so re-run the `u_injas_chk` checkers.
- **To confirm with RTL:** whether RTL also resets on either path. If it does, this is a real design starvation issue, not only a model bug.
- The `sweep[100..120]` bound is not guaranteed to pass: messages ahead in the TA FIFO, token contention, and the egress-vs-TA reserved-slot issue (next steps, item 2) still add to the wait. The liveness assert should now be provable.

---

## 11. TA symbolic-entry covers bounded – impossible `symb_msg_in` gate

**FSDB:** none (cover regression: 38 bounded entries, 11 unique covers)

**Bounded covers**
```
*.cms_ta_inst.*.COV_symb_msg_entered_ta          (bound 20-24)
*.cms_ta_inst.*.COV_symb_presented_left          (bound 20-38)
*.cms_ta_inst.*.COV_symb_presented_tagged_left   (bound 20-38)
*.cms_ta_inst.*.COV_symb_presented_right         (bound 20-51)
*.cms_ta_inst.*.COV_symb_presented_tagged_right  (bound 20-51)
```

**What happened**
1. `symb_msg_in` is a flop that goes high the cycle **after** the symbolic message is accepted into this TA, and stays high until it leaves.
2. Each cover required `symb_msg_in` **and** the symbolic message on the TA input (or being accepted) in the same cycle, i.e. a second copy arriving while the first is still inside.
3. The environment allows only one symbolic message in the mesh at a time (`no_new_symb_msg_can_enter_mesh_through_domain_*_unless_previous_one_is_out`, `symb_msg_can_enter_only_from_one_domain_in_the_mesh`, `symb_msg_can_enter_only_at_one_node_in_the_entire_mesh_through_a_particular_agt` in `mesh/sva/mesh_top_properties.sv`).
4. Proving unreachability needs a mesh-wide invariant ("TA holds symb ⇒ no other copy anywhere") that induction cannot find, so the engines keep searching and report bounded.

**Root cause:** checker bug. The `symb_msg_in &&` precondition makes these covers logically unreachable; more runtime or engines would not help.

**Fix:** drop the `symb_msg_in` gate; the covers now witness the arrival event itself.

| File | Line | Change |
|------|------|--------|
| `cms/cms_ta.sv` | 549–553 | `COV_symb_msg_entered_ta`: removed `symb_msg_in &&` |
| `cms/cms_ta.sv` | 569 | `COV_symb_presented_left`: removed `symb_msg_in &&` |
| `cms/cms_ta.sv` | 577 | `COV_symb_presented_tagged_left`: removed `symb_msg_in &&` |
| `cms/cms_ta.sv` | 581 | `COV_symb_presented_right`: removed `symb_msg_in &&` |
| `cms/cms_ta.sv` | 583 | `COV_symb_presented_tagged_right`: removed `symb_msg_in &&` |
| `cms/cms_ta.sv` | 573 | `COV_left_nexthop_leftta`: removed `symb_msg_in &&` (see 11b) |
| `cms/cms_ta.sv` | 582 | `COV_right_nexthop_rightta`: removed `symb_msg_in &&` (see 11b) |

```verilog
COV_symb_msg_entered_ta: cover property(@(posedge clk) disable iff(!resetn)
   (left_valid_in  && left_ready_out  && (left_msg_in.fixed_sb  == symb_msg)) ||
   (right_valid_in && right_ready_out && (right_msg_in.fixed_sb == symb_msg)));
```

**Impact**
- Checker-only change; no RTL/model behaviour changes. Removes 23 of the 38 bounded entries (5 covers × instances).
- `COV_symb_msg_entered_ta` now marks the start event of `ta_fwd_prog_safety`, so a hit confirms that check is non-vacuous for that TA.
- Not changed (reachable but deep, 36–60 cycles): `COV_ta_left_presented`, `COV_ta_right_presented`, `COV_msg_entered_ta`. These need a different message to arrive while symb is inside the TA.
- If the fixed covers are still deep, pin `symb_msg` per task (`ta_valid`, `ta_col`, `src_*`, `dst_row`) or chain from `COV_symb_presented_tagged_*` traces.

### 11b. `COV_left_nexthop_leftta` / `COV_right_nexthop_rightta` – gate did not match intent

**Intent (from the cover's own comment, step (3)):** confirm that the upstream TGR tags *any* presented message with `next_hop == LEFT_TA / RIGHT_TA`, i.e. that the TA accept path is exercised at all. This is a tagging check, independent of the symbolic message.

**Why the old form was wrong for that intent**
1. **The gate is unrelated to the intent.** `symb_msg_in &&` asks for a *second, different* message to be tagged for the TA while the symbolic one is still buffered inside. That is a contention scenario, not a tagging check, and it forces a 36–60-cycle trace (symb msg must first travel to and enter the TA).
2. **It duplicated `COV_ta_left_presented` / `COV_ta_right_presented`.** `cms/cms_top.sv:754-758` drives `ta_left_valid_in` only for hring messages with `ta_valid && !ta_used && ta_col == MY_COLUMN`, and `cms/cms_tgr.sv:409` tags exactly those messages `next_hop = LEFT_TA` (right side is symmetric), so the `next_hop` term was effectively always true and the cover reduced to `symb_msg_in && left_valid_in`. The regression agrees: on the left side both covers bounded at the same depth (36) with nearly the same runtime (26067 s vs 26587 s); the right side did not line up as closely (51 vs 58–60), so treat this as supporting evidence, not proof.
3. **The suggested alternative (`fixed_sb == symb_msg` instead of `symb_msg_in`) was rejected**: it is character-for-character `COV_symb_presented_tagged_left/right`, so it adds no new information.

**Fix:** remove the gate so the cover checks exactly what its comment says:
```verilog
COV_left_nexthop_leftta:   cover property(@(posedge clk) disable iff(!resetn) left_valid_in  && (left_msg_in.var_sb.next_hop  == LEFT_TA));
COV_right_nexthop_rightta: cover property(@(posedge clk) disable iff(!resetn) right_valid_in && (right_msg_in.var_sb.next_hop == RIGHT_TA));
```

**Coverage is kept:**
| Question | Cover |
|----------|-------|
| Is any message tagged for this TA? | `COV_left/right_nexthop_*` (now shallow) |
| Does the symbolic message get tagged for this TA? | `COV_symb_presented_tagged_left/right` |
| Does other traffic arrive while symb is inside (contention)? | `COV_ta_left/right_presented` (unchanged) |

**Expected result:** both covers should hit at a shallow depth (one message travelling from an agent to the TA), instead of staying bounded at 36–60. They are another 4 of the 38 bounded entries.

> **Superseded in part by #12a:** at D2 hops 0/7 `COV_left_nexthop_leftta` and at D2 hops 3/4 `COV_right_nexthop_rightta` are illegal (that tag never reaches those TAs). Removing `symb_msg_in` alone did not fix those instances; #12a adds the side-based guard.

---

## 12. Remaining bounded covers – TA port legality, TGR credit budget, D2 TA credit return

**FSDB:** none (cover regression; the last 11 of the 38 bounded entries plus the instances of #11b that stayed illegal).

**Bounded covers handled here**
```
cms_ta_inst.*.COV_ta_left_presented / COV_ta_right_presented         (bound 36-56)
cms_ta_inst.*.COV_left_nexthop_leftta / COV_right_nexthop_rightta    (illegal instances, see 12a)
cms_ta_inst.*.COV_symb_presented_tagged_left / _right                (illegal instances, see 12a)
cms_tgr_inst.gen_buf_full_cov.COV_tgr_all_buffers_congested          (5 instances, bound 17-27)
cms_ta_inst.gen_ta_credit_cov.gen_d2_credit.COV_ta_credit_returned   (D2 TAs, bound 21)
```

### Background: how a turned message reaches a TA (needed for 12a)

> **CORRECTED in #14.** The slot order below is wrong: in the `{...}` port concatenation the first element is the MSB (slot 5), so the ring flows the other way. Turned traffic arrives **directly** on the accepting port; the opposite port never sees it. The accepting-side rule (`ASF_ON_RIGHT` → left) is still right; the "passes the ASF-facing port first" claim is wrong. See #14 for the corrected picture.

Every cross-domain hring is a 3-node **folded** `mesh_ring` (`mesh/sva/mesh_top.sv:1447` for D12, `:2436` for D32). Data moves slot `0→1→2→3→4→5→0` (`mesh/sva/mesh_ring.sv:271-276`), so each end node U-turns:

```
D12 ring:  [0] D1col0.left_in  → [1] ASF → [2] D2(hop0/7).left_in  ─U-turn→
           [3] D2(hop0/7).right_in → [4] ASF → [5] D1col0.right_in  ─U-turn→ [0]
D32 ring:  [0] D2(hop3/4).left_in → [1] ASF → [2] D3.left_in ─U-turn→ [3] D3.right_in → [4] ASF → [5] D2(hop3/4).right_in ─U-turn→ [0]
```

- `left_in` = message coming *from the left neighbour*; `right_in` = from the right neighbour.
- The sending TGR tags `RIGHT_TA` when `ta_col > MY_COLUMN` and `LEFT_TA` when `ta_col < MY_COLUMN` (`cms/cms_tgr.sv` arbitration ranges and `next_hop` assignment, ~line 405-420). ASF does not rewrite `next_hop`.
- `cms/cms_top.sv:754-758` (and `:854-858`) present a hring msg to the TA when `ta_valid && !ta_used && ta_col == MY_COLUMN` – **`next_hop` is not checked** – but `cms_ta` accepts on the left port only `LEFT_TA` and on the right port only `RIGHT_TA` (`cms/cms_ta.sv:79-80`).
- Result: a turned message first passes the **ASF-facing** port (wrong tag → not accepted, not dropped → passes), U-turns at the hring edge, and is accepted on the **port facing away from the ASF**.

| TA instance | `ASF_ON_RIGHT` | Only tag that can arrive | Accepted on | Passes (presented only) on |
|---|---|---|---|---|
| D1 col0 row1 | 1 | `LEFT_TA` (from D2) | left | right |
| D2 hop 0 / hop 7 (col3, D12 side, `IS_TOP_CMS=1`) | 0 | `RIGHT_TA` (from D1) | right | left |
| D2 hop 3 / hop 4 (col3, D32 side, `IS_TOP_CMS=0`) | 1 | `LEFT_TA` (from D3) | left | right |

Proof the other tag cannot exist at each TA: the senders on the D12 ring are D1 col0/1 and D2 col3, so `LEFT_TA && ta_col==3` would need a sender with column > 3, and `RIGHT_TA && ta_col==0` a sender with column < 0. On the D32 ring the senders are D2 col3 and D3 cols 5/6, so `RIGHT_TA && ta_col==3` would need a sender with column < 3.

### 12a. TA cover guards – checker bug

**What was wrong**
1. `if (MY_COLUMN != 0)` around `COV_ta_right_presented` and the right-side symbolic covers claimed "col0 never drives `right_valid_in`". That is false: D2→D1 turns arrive at D1 col0 on `right_in` first. The guard removed legal covers at col0.
2. Column 3 hosts TAs that accept on **different** sides (right at hops 0/7, left at hops 3/4), so no column-based guard can be correct. With the old guard:
   - D2 hops 0/7: `COV_left_nexthop_leftta`, `COV_symb_presented_tagged_left` were instantiated but are **illegal** (no `LEFT_TA` can arrive).
   - D2 hops 3/4: `COV_right_nexthop_rightta`, `COV_symb_presented_tagged_right` were instantiated but are **illegal** (no `RIGHT_TA` can arrive).
   These can never be covered and the tool cannot prove it quickly, so they show as bounded forever.
3. `COV_ta_left/right_presented` were gated by `symb_msg_in`, which asks for a *second* message to arrive while the symbolic one is still inside – legal but 36–56 cycles deep, and not what the comment ("is a TA-bound message even presented?") asks. The contention scenario stays covered by `COV_msg_entered_ta`.

**Fix (`cms/cms_ta.sv`)**

| Line | Change | Why |
|------|--------|-----|
| 533-540 | `COV_ta_left_presented` / `COV_ta_right_presented`: removed `symb_msg_in &&`; removed the `MY_COLUMN != 0` guard; comment corrected (presentation does not check `next_hop`) | Both ports legally see turn traffic at every TA; gate did not match intent |
| 572 | `COV_symb_presented_right`: moved out of the column guard | Symbolic msg passes the ASF-facing port at every TA, legal on both sides |
| 576-583 | `COV_left_nexthop_leftta` + `COV_symb_presented_tagged_left` only `if (ASF_ON_RIGHT)`; `COV_right_nexthop_rightta` + `COV_symb_presented_tagged_right` only `else` | Tagged covers exist only on the accepting side; `ASF_ON_RIGHT` (already a `cms_ta` localparam) selects it for all 5 TA instances |

**Scenarios ruled out:** tagged covers on the passing side (4 illegal instances removed); no other cover touched.

### 12b. `COV_tgr_all_buffers_congested` – unreachable by credit budget, plus a D2 credit-bypass bug

**Cover:** `fifo_colloc_right_full && fifo_colloc_left_full && (|fifo_full)` – three TGR FIFOs full at the same time. TGR FIFOs are written unconditionally (`up_ready_out = dn_ready_out = 1`), so occupancy is bounded only by the credits held by the senders.

**Credit budget** (`MAX_TGR_CREDITS_PER_EGRESS = 2`, colloc split 1 up + 1 dn, `MAX_CSB_CREDITS_PER_TA = 2`, `mesh/sva/mesh_top.sv:24-29`; FIFO depth `TGR_BUFFER_DEPTH_EFF` = 12 in D2, 4 in D1, `cms/cms_tgr.sv:72`):

| TGR instance | Needed (3 × depth) | Max messages the credits allow | Verdict |
|---|---|---|---|
| D1 col0 row1 | 12 | rows 0/2/3 egress 3×2 + own colloc 2 = **8** (the row-1 TA never sends to its own row) | unreachable |
| D2 hop 4 / 7 | 36 | 7 other egresses ×2 + own colloc 2 + 3 other D2 TAs ×2 = **22** | unreachable |
| D2 hop 0 / 3 (before fix) | 36 | **unlimited** – see bug below | reachable only through the bug |
| D2 hop 0 / 3 (after fix) | 36 | **22** | unreachable |

**Bug found (model behaviour):** `cms/cms_egress.sv` and `cms/crs_egress.sv` freeze the egress credit counter and skip the credit check for `rowid == 0 || rowid == 3`. That rule is for the **bufferless D1/D3 CRS edge rows**, which return no credits. It was also applied in D2, where `rowid` is the ring hop id and hops 0 and 3 are **SCMS hops with real 12-deep TGR FIFOs**. Every D2 egress could therefore send to hops 0 and 3 without credits, so those TGR FIFOs could overflow.

**Fix**

| File | Line | Change |
|------|------|--------|
| `cms/cms_egress.sv` | 269 | counter freeze only when `!IS_CMS_IN_D2 && (rowid==0 \|\| rowid==3)` |
| `cms/cms_egress.sv` | 336, 340 | credit-check bypass in `fifo_dn/up_req_valid` only when `!IS_CMS_IN_D2 && ...` |
| `cms/crs_egress.sv` | 239 | same, with `!IS_CRS_IN_D2` |
| `cms/crs_egress.sv` | 316, 320 | same, with `!IS_CRS_IN_D2` |
| `cms/cms_tgr.sv` | 794 | `COV_tgr_all_buffers_congested` removed (one-line comment left with the reason) |

**Why removing the bypass in D2 is safe:** D2 hops 4/7 already use the credited path with exactly the same return logic. The TGR returns egress credits keyed on `src_row`, which the global routing cns pin to the hop id in D2 (`cms/egress_global_routing_cns.sv:19,171`). `crs_top` accepts any return with `dst_rowid == MY_ROW_INT` (`cms/crs_top.sv:138`), and `cms_top` any return with `dst == CMS_EGRESS` (`cms/cms_top.sv:223`), so the TGR's returns at hops 0/3 now reach the egress exactly as they already do for hops 4/7.

**Scenarios ruled out:** D1/D3 behaviour unchanged (the bypass is still active there, where rows 0/3 really are bufferless). The single-FIFO covers `COV_*_valid_out_after_colloc/noncolloc_buffer_full` stay; they fit within the budget.

### 12c. `COV_ta_credit_returned` (D2) – D2 TA credits never come back (model bug)

**What happened**
1. A D1/D3→D2 turn enters the D2 ring at a TA on hop 7 (D1 col0), 0 (D1 col1), 3 (D3 col5) or 4 (D3 col6). The TA writes its hop into `var_sb.hop_src` (`cms/cms_ta.sv:290,305`); ring stations do not rewrite it.
2. The destination returns a TA credit and `cms_top` forwards it to the TA only if `dst_rowid == MY_ROW_INT` (the TA's hop) (`cms/cms_top.sv:292-298`).
3. **CSB destination (SCRS hops 1/2/5/6):** `cms/crs_csb.sv` keyed the TA return on `fixed_sb.src_row`, the original **agent row** (D1 col0: 0..3; D1 col1 / D3: 1). That is never 0, 3, 4 or 7 for the TA that turned the message, so the credit went to the wrong hop (hop 1 or 2). There the `crs_top` filter has no `dst` type check, so hop 1/2's egress silently absorbed it as an extra egress credit.
4. **TGR destination (SCMS hops 0/3/4, reachable: `cms/egress_d1_to_d2_cns.sv` only forbids the source's own pivot hop):** `cms/cms_tgr.sv` keyed the TA return on `fixed_sb.ta_row`, which the cns pin to **1** for every D1/D3→D2 turn (`ASM_d1_ta_row_dst_d2`, `ASM_d3_ta_row_dst_d2`). On top of that, the D2 TA counted only `src == CSB` returns (`CSB2TA_credit_counter`), so TGR returns were ignored even when correctly addressed.
5. Net effect: every D2 TA starts with `MAX_CSB_CREDITS_PER_TA = 2` per destination hop and **never gets any back**. After two turns to a hop it is blocked on that hop forever. `ta_fwd_prog_safety` hides this (missing credit counts as a stall), but `symb_msg_will_eventually_get_out_of_ta` cannot hold at D2 TAs, and `COV_ta_credit_returned` cannot be hit.

**Fix**

| File | Line | Change |
|------|------|--------|
| `cms/crs_csb.sv` | 143-145 | `CSB2TA_credit_return[rowid]` keys on `IS_CRS_IN_D2 ? var_sb.hop_src : fixed_sb.src_row` (later made unconditional `hop_src` in #13) |
| `cms/cms_tgr.sv` | 388-390, 396-397, 402, 414 | new `right_in_var_sb` / `left_in_var_sb`: the granted message's received `var_sb`, captured **before** `hop_src` is overwritten with `MY_COLUMN` |
| `cms/cms_tgr.sv` | 433-436 | `TGR2TA_credit_return[rowid]` keys on `IS_CMS_IN_D2 ? *_in_var_sb.hop_src : fixed_sb.ta_row` |
| `cms/cms_ta.sv` | 207-212 | D2 `CSB2TA_credit_counter` also adds `TGR2TA_credit_return_up/dn` (matched on `src_crsid`, which the TGR sets to `MY_CRS_ID` in D2) |
| `cms/cms_ta.sv` | 614 | `COV_ta_credit_returned` (D2) also fires on TGR-sourced returns |

Why `hop_src` is the right key: it is written only when a block injects onto a ring (egress, TA, TGR) and carried unchanged by `mesh_ring`; `crs_csb` stores the full message (`var_sb` included). `hop_src` is `GREATER_OF_ROW_COL` = 3 bits, enough for hops 0..7. `TGR2TA_*` and `CSB2TA_*` come from the same credit-ring slot with different `src`, so they are never valid in the same cycle and cannot double-count.

**Scenarios ruled out:** all three changes are behind `IS_CRS_IN_D2` / `IS_CMS_IN_D2`; D1/D3 keying is unchanged. A TA never sends to its own hop (`rowid != MY_ROW_INT`), so no self-return case exists.

**Impact**
- D2 TAs get credits back from both CSB and TGR destinations; `COV_ta_credit_returned` becomes reachable (gated by `symb_msg_in` it shows a credit arriving while the symbolic message is waiting – the stall-release event of `ta_fwd_prog_safety`).
- Hop 1/2 egress counters no longer receive stray TA credits.
- Re-run the D2 TA liveness/`fwd_prog` checks, D2 egress/TGR slot checks, and D2 CSB checks.

### Expected regression result after #11 + #12

| Cover | Before | After |
|---|---|---|
| `COV_ta_left/right_presented` | bounded 36–56 | shallow hit at all 5 TAs |
| `COV_*_nexthop_*`, `COV_symb_presented_tagged_*` | bounded (illegal instances) | instantiated only on the accepting side; should hit |
| `COV_tgr_all_buffers_congested` | bounded ×5 | removed (unreachable by credit budget) |
| `COV_ta_credit_returned` | bounded ×2 | reachable |

---

## 13. D1 col0 TA – credits for its destination rows never come back

**FSDB:** none (found by analysis in #12, confirmed with probe covers).

**Affected check:** `D1_SCMS_COL[0].D1_SCMS_ROW[1].*.cms_ta_inst.symb_msg_will_eventually_get_out_of_ta` (liveness). `ta_fwd_prog_safety` cannot see it: it uses `stall = !TGR2TA_credit_avail[symb_msg.dst_row]`, so a TA with no credit is counted as stalled and its timer never runs.

### Background: the two credit loops around the D1 col0 TA

```
D2 hop-7 TGR ──hring──► D1 col0 row1 TA ──D1 col0 vring──► D1 row 0 / 2 / 3
  Loop A: TGR holds TA2TGR credits,        Loop B: TA holds TGR2TA_credit_counter[row],
          TA returns them (works)                  the destination must return them (BROKEN)
```

- Loop A (into the TA) is fine: the TA returns the hop-7 TGR's credits on the hring credit ring.
- Loop B (out of the TA) is broken. `TGR2TA_credit_counter[row]` starts at `MAX_TGR_CREDITS_PER_TA = 2`, each send to `row` takes one, and the TA may only send while it is non-zero (`fifo_up/dn_req_valid` are gated by `TGR2TA_credit_avail[row]`).
- The name assumes a **TGR** at the destination row. In D1 col0 the only TGR is at row 1 (the TA's own row, never a destination). The real destinations are fixed by `mesh/sva/mesh_top.sv:789` and `:909`, and by `ASM_d2_out_ta_when_indirect` (`cms/egress_d1_to_d2_cns.sv:296-301`, `NUM_ROWS_D1 = 2*NUM_ROWS = 8` → `dst_row ∈ {0, 2, 3}`):

| Dest row | Block | Credit returned? (before fix) | Counted by the TA? (before fix) |
|---|---|---|---|
| 0 | `crs_bufferless` | never – return outputs tied `'0` (`cms/crs_bufferless.sv:203-204`) | – |
| 2 | `crs_top` / `crs_csb` | yes, `src = CSB`, but addressed with `dst_rowid = src_row` (the D2 source hop), so it reached row 1 only when the source was hop 1 | **no** – `cms/cms_top.sv:292` passes only `src == TGR` into `TGR2TA_credit_return_*`; the D1 branch never read `CSB2TA_credit_return_*` |
| 3 | `crs_bufferless` | never | – |

Side effect of the old `src_row` addressing: a row-2 CSB return for a message from D2 hop 0 or 3 went to D1 row 0 or 3 (`dst_rowid = 0/3`). `crs_bufferless.sv:139-140` accepts any return with a matching `dst_rowid` without checking `dst`, so that bufferless row's egress got a stray credit towards row 2. Returns for D2 hops 4-7 were outside the D1 CSB's row range and never accumulated at all.

### Evidence (probe covers added before the fix)

| Cover | Result | Meaning |
|---|---|---|
| `COV_d1_ta_csb_return_dropped` | covered | CSB returns reach the TA and are dropped |
| `COV_d1_ta_any_tgr_return` | unreachable | the only kind of return the TA counted never exists |
| `gen_d1_credit_probe[0/2/3].COV_d1_ta_credit_exhausted_row` | covered | each row's counter reaches 0 |
| `gen_d1_credit_probe[0/2/3].COV_d1_ta_blocked_row` | covered | a message waits for that row with no credit |
| `gen_d1_credit_probe[0/2/3].COV_d1_ta_credit_recovered_row` | unreachable | the counter never goes back above 0 |

**Root cause:** the D1 TA's credit loop was written for a TGR destination. Its real destinations are a CSB (row 2), whose returns it ignored and which addressed them by the wrong field, and two bufferless CRS (rows 0/3), which never return credits. After 2 turns to a row the TA can never send to that row again.

### Fix

| # | File | Line | Change | Why |
|---|------|------|--------|-----|
| 1 | `cms/cms_ta.sv` | 191-192 | D1 branch of `TGR2TA_credit_counter[rowid]` also adds `CSB2TA_credit_return_up/dn.num_credits` when `src_rowid == rowid`, gated by `IS_CMS_IN_D1` | Row 2 is a CSB; its returns arrive as `CSB2TA_credit_return_*` (`src == CSB`). `crs_csb` sets `src_rowid = MY_ROW_INT = 2`, so the match lands on the right row. `TGR2TA_*` and `CSB2TA_*` come from the same credit-ring slot with different `src`, so they never fire together. |
| 2 | `cms/cms_ta.sv` | 179-180 | new `localparam bit D1_BUFLESS_DST = IS_CMS_IN_D1 && (MY_COLUMN == 0) && (rowid == 0 \|\| rowid == 3)` | Same row set as the `crs_bufferless` instantiation at `mesh/sva/mesh_top.sv:789` |
| 3 | `cms/cms_ta.sv` | 185 | counter update only when `!D1_BUFLESS_DST` (frozen at its reset value for rows 0/3) | Without a return the counter would wrap below 0 (it is `$clog2(2)+1` bits) |
| 4 | `cms/cms_ta.sv` | 197-201 | `TGR2TA_credit_avail[rowid] = D1_BUFLESS_DST \|\| (old expression)` | Bufferless rows always sink; same bypass the egresses already use (`cms/cms_egress.sv:269/336/340`, `cms/crs_egress.sv:239/316/320`) |
| 5 | `cms/crs_csb.sv` | 142-145 | `CSB2TA_credit_return[rowid]` keys on `var_sb.hop_src` in **all** domains (was `IS_CRS_IN_D2 ? hop_src : src_row` after #12c) | The TA writes its own row into `hop_src` (`cms/cms_ta.sv` up/dn output: `hop_src <= MY_ROW_INT` in D1), the vring carries it unchanged, and `crs_csb` stores the full message. `src_row` is the D2 source hop, which is not the TA's row. |
| 6 | `cms/cms_ta.sv` | 609-610 | D1 `COV_ta_credit_returned` re-enabled; fires on `TGR2TA_*` or `CSB2TA_*` returns | It was commented out because it could never be hit |
| 7 | `cms/cms_ta.sv` | 616-621 | probe covers kept; `gen_dst_row` now skips rows 0/3 at D1 col0; comment updated with post-fix expectations | Rows 0/3 are bypassed, so exhausted/blocked/recovered would be unreachable by construction there |

```verilog
localparam bit D1_BUFLESS_DST = IS_CMS_IN_D1 && (MY_COLUMN == 0) && ((rowid == 0) || (rowid == 3));
...
else if (!D1_BUFLESS_DST) begin
   TGR2TA_credit_counter[rowid] <= TGR2TA_credit_counter[rowid]
      + TGR2TA returns (src_rowid == rowid)
      + (IS_CMS_IN_D1 ? CSB2TA returns (src_rowid == rowid) : 0)
      - sends to rowid;
end
assign TGR2TA_credit_avail[rowid] = D1_BUFLESS_DST || (counter != 0 && counter != sends_this_cycle);
```

### Scenarios ruled out / unchanged

- **D2:** unchanged. D2 uses its own `CSB2TA_credit_counter` branch; `crs_csb` already used `hop_src` there (#12c), so change 5 is a no-op for D2.
- **D3 and D1 col1:** the `IS_CMS_IN_D1` and `MY_COLUMN == 0` gates keep the TA logic unchanged there. Their TAs are never used (no vring turn traffic), so no `ta_used` message reaches a D3 or D1-col1 CSB and change 5 has no effect.
- **D1 TA sending to its own row:** impossible (`rowid != MY_ROW_INT` has no FIFO), so no self-return case.
- **Loop A** (TA → hop-7 TGR credits): untouched.

### Impact / expected results after re-run

| Cover / check (D1 col0 TA) | Before | Expected after |
|---|---|---|
| `COV_d1_ta_csb_return_dropped` | covered | covered (now a counted return, name kept for traceability) |
| `COV_d1_ta_any_tgr_return` | unreachable | unreachable (no TGR at any destination row) |
| `gen_d1_credit_probe[2].COV_d1_ta_credit_exhausted_row` / `_blocked_row` | covered | covered (credits can still run out temporarily) |
| `gen_d1_credit_probe[2].COV_d1_ta_credit_recovered_row` | unreachable | **covered** |
| `gen_d1_credit_probe[0/3].*` | covered / unreachable | not generated (rows bypassed) |
| `COV_ta_credit_returned` (D1) | commented out | covered |
| `symb_msg_will_eventually_get_out_of_ta` (D1 col0) | could not hold | should be provable (subject to InjAS issues in #10 / next steps item 2) |

Also re-run: the row-2 CRS checks (`csb_fwd_prog_safety`, CSB slot checks) and the D1 col0 bufferless egress checks, since stray credits from the old `src_row` addressing no longer reach rows 0/3.

---

## 14. TA "presented" covers on the non-accepting port – illegal (corrects #12a)

**Source:** regression after #11–#13 (~12–14 h).

**Undetermined (bounded) covers**
```
D1_SIDE_D2_SCMS_COL[2].D1_SIDE_D2_SCMS_ROW[0].scms_d2_inst.cms_ta_inst.genblk5.COV_ta_left_presented     Bcustom7 90
D1_SIDE_D2_SCMS_COL[2].D1_SIDE_D2_SCMS_ROW[0].scms_d2_inst.cms_ta_inst.genblk5.COV_symb_presented_left   Bcustom7 84
D1_SIDE_D2_SCMS_COL[2].D1_SIDE_D2_SCMS_ROW[1].scms_d2_inst.cms_ta_inst.genblk5.COV_ta_left_presented     Bcustom4 42
D1_SIDE_D2_SCMS_COL[2].D1_SIDE_D2_SCMS_ROW[1].scms_d2_inst.cms_ta_inst.genblk5.COV_symb_presented_left   Hts      47
D3_SIDE_D2_SCMS_COL[0].D3_SIDE_D2_SCMS_ROW[0].scms_d2_inst.cms_ta_inst.genblk5.COV_ta_right_presented    Bcustom7 76
D3_SIDE_D2_SCMS_COL[0].D3_SIDE_D2_SCMS_ROW[0].scms_d2_inst.cms_ta_inst.genblk5.COV_symb_presented_right  Bcustom7 76
D3_SIDE_D2_SCMS_COL[0].D3_SIDE_D2_SCMS_ROW[1].scms_d2_inst.cms_ta_inst.genblk5.COV_ta_right_presented    Bcustom7 53
D3_SIDE_D2_SCMS_COL[0].D3_SIDE_D2_SCMS_ROW[1].scms_d2_inst.cms_ta_inst.genblk5.COV_symb_presented_right  Bcustom7 74
```

**Unreachable (proven) covers**
```
D1_SCMS_COL[0].D1_SCMS_ROW[1].D1_SCMS_ROW_1.scms_d1_inst.cms_ta_inst.genblk5.COV_ta_right_presented                         AMcustom9 (27)
D1_SCMS_COL[0].D1_SCMS_ROW[1].D1_SCMS_ROW_1.scms_d1_inst.cms_ta_inst.genblk5.COV_symb_presented_right                       Mpcustom3 (12)
D1_SCMS_COL[0].D1_SCMS_ROW[1].D1_SCMS_ROW_1.scms_d1_inst.cms_ta_inst.gen_ta_credit_cov.gen_d1d3_credit.COV_d1_ta_any_tgr_return  Ncustom6 (26)
```

All 10 TA "presented" entries are on the **non-accepting** port of their TA (D2 hops 0/7: left; D2 hops 3/4 and D1 col0: right). The tool proved the D1 col0 ones unreachable quickly; the D2 ones are the same situation in a bigger state space, so they stay undetermined.

### Root cause: #12a misread the ring direction (checker bug)

`mesh_ring` moves data from slot `i` to slot `i+1` (`mesh/sva/mesh_ring.sv:271-276`). In the port concatenation `{a, b, c, d, e, f}` at `mesh/sva/mesh_top.sv:1454-1457` the **first element is the MSB, i.e. slot 5**, not slot 0. #12a read it the other way round. The real slot order is:

| Slot | D12 ring (`mesh_top.sv:1454-1457`) | D32 ring (`mesh_top.sv:2443-2448`) |
|---|---|---|
| 5 | D1 col0/1 **left** port | D2 hop 4/3 **left** port |
| 4 | ASF left lane | ASF left lane |
| 3 | D2 hop 7/0 **left** port | D3 col6/5 **left** port |
| 2 | D2 hop 7/0 **right** port | D3 col6/5 **right** port |
| 1 | ASF right lane | ASF right lane |
| 0 | D1 col0/1 **right** port | D2 hop 4/3 **right** port |

So the flows are:

```
D12 ring:  D1.right_out [0] → ASF right [1] → D2.right_in [2]        (D1→D2 turns: RIGHT_TA, accepted on D2 right)
           D2.left_out  [3] → ASF left  [4] → D1.left_in  [5]        (D2→D1 turns: LEFT_TA,  accepted on D1 left)
           D1.left_out  [5] → D1.right_in [0]   (own U-turn)          D2.right_out [2] → D2.left_in [3]   (own U-turn)
D32 ring:  D3.left_out  [3] → ASF left  [4] → D2.left_in  [5]        (D3→D2 turns: LEFT_TA,  accepted on D2 left)
           D2.right_out [0] → ASF right [1] → D3.right_in [2]
           D2.left_out  [5] → D2.right_in [0]   (own U-turn)          D3.right_out [2] → D3.left_in [3]   (own U-turn)
```

- A turned message arrives **directly** on the port facing away from the ASF, already carrying the matching tag. There is no pass-by on the other port.
- The other port only receives the node's **own** U-turned output. The TGR never sends a message with `ta_col == MY_COLUMN` (that is the colloc path, `cms/cms_tgr.sv` `next_hop = COLLOC_DSTBRIDGE`), so `hring_*_msg_for_ta` (`cms/cms_top.sv:754`, `:854`) is never true there.
- Therefore every "presented" cover on the non-accepting port is **illegal**. The accepting-side rule from #12a (`ASF_ON_RIGHT` → left, else right) was correct; only the "presented on both ports" conclusion was wrong.

| TA instance | `ASF_ON_RIGHT` | Accepting port (turn traffic arrives here) | Other port |
|---|---|---|---|
| D1 col0 row1 | 1 | left | right – never sees turn traffic (proven unreachable) |
| D2 hop 0 / 7 (D12 side, `IS_TOP_CMS=1`) | 0 | right | left – never sees turn traffic (undetermined 42–90) |
| D2 hop 3 / 4 (D32 side, `IS_TOP_CMS=0`) | 1 | left | right – never sees turn traffic (undetermined 53–76) |

### Fix (`cms/cms_ta.sv`, checks only)

| Line | Change | Why |
|------|--------|-----|
| 541-549 | `COV_ta_left_presented` only `if (ASF_ON_RIGHT)` (`gen_left_presented_cov`); `COV_ta_right_presented` only `else` (`gen_right_presented_cov`); comment corrected | Turn traffic is presented only on the accepting port |
| 577-590 | `COV_symb_presented_left` moved into `gen_left_tagged_covs`, `COV_symb_presented_right` into `gen_right_tagged_covs`; comment corrected | Same reason; the symbolic message is a turned message |
| 619-622 | `COV_d1_ta_any_tgr_return` commented out with a one-line reason | Proven unreachable as predicted in #13: no D1 col0 destination row has a TGR, so a TGR-sourced credit return can never exist |

**Scenarios ruled out:** 10 illegal "presented" instances (2 per non-accepting port × 5 TAs) and the expected-unreachable TGR probe. No other cover or any design logic changed.

**Hierarchy note:** the covers now live under `gen_left_presented_cov` / `gen_right_presented_cov` / `gen_left_tagged_covs` / `gen_right_tagged_covs` instead of `genblk5` directly, so the paths in the report will change.

**Expected result:** none of the 11 entries above remain. The accepting-port presented covers (`COV_ta_left_presented` at D1 col0 and D2 hops 3/4, `COV_ta_right_presented` at D2 hops 0/7) should be covered.

---

## 15. D1 col0 row1 egress colloc-DN FIFO – TGR colloc FIFO overflow drops the egress's message

**FSDB:** `mesh/scripts/C0R1_egr_fifo_eve_out.fsdb` (0–120 ns, 10 ns clock)

**Failing assert**
```
mesh_top.D1_SCMS_COL[0].D1_SCMS_ROW[1].D1_SCMS_ROW_1.scms_d1_inst.cms_egress_inst
  .genblk1[1].genblk1.egress_fifo_per_colloc_dn_dst.gen_slot_chk.gen_slot[1].AST_slot_msg_in_eventually_out
```

### Background: the colloc path and its credit

- The egress sends a **collocated** message (routing hop == its own row) straight into the TGR of the same CMS (`cms/cms_top.sv:599-685`, `next_hop = COLLOC_TGR`). Agent 0 uses the UP path, agent 1 the DN path.
- Each direction has `MAX_TGR_CREDITS_PER_EGRESS >> 1 = 1` colloc credit (`cms/cms_egress.sv:289-291`). It comes back only when the TGR forwards that message out (`TGR2EGRESS_colloc_credit_return`, `cms/cms_tgr.sv` ~line 440).
- So if the TGR ever loses the message, the egress's colloc credit for that direction is gone for good and the colloc FIFO can never drain.

### What happened (decoded from the FSDB)

**Egress colloc-DN FIFO (depth 2):**

| t | Event |
|---|---|
| 0 | agt1 msg A written to slot 0 |
| 20 | A sent to own TGR; DN colloc credit 1→0 |
| 40 | TGR returns A's credit; slot 1 written |
| 60 | msg **B** (agt1, src_row 1, dst (row 1, col 0)) sent to TGR; credit 1→0; slot 0 written |
| 70 | slot 1 written (the instance that fails) |
| 70 → end | credit stays 0, no return ever arrives |

**TGR `tgr_fifo_per_colloc_right_dst` (depth 4, takes `src_agt==1 && dst_col==0`):**

| t | `wr_en` | wr slots | written (source row) | read |
|---|---|---|---|---|
| 20 | dn | 0 | A (1, own egress) | – |
| 30 | dn+up | 1, 2 | X1 (2), X2 (0) | – |
| 40 | dn+up | 3, 0 | X3 (2), X4 (0) | A → credit returned |
| 50 | – | – | – | X1; FIFO now **full** (`roll_over=1`, wr==rd==1) |
| 60 | dn+up | 1, 2 | Y1 (3), **B** (1) | X2 (still full afterwards) |
| **70** | **up** | **3** | **Y2 (3)** | **none** – right arbiter granted column 3 (`fifo_right_gnt_q=1000`) → **write while full** |
| 80 | – | – | – | Y2 |
| 90 | – | – | – | `empty=1` |

At t=70 the FIFO held X3, X4, Y1, B. The overflowing write overwrote X3 with Y2 and moved `wr_ptr` 3→0; with `rd_ptr=3, roll_over=1` the FIFO now believes it holds one entry. **X3 (row 2), X4 (row 0), Y1 (row 3) and B (row 1) are lost.** B never leaves the TGR, so `TGR2EGRESS_colloc_credit_return[1]` never fires for it (it is `00` at t=80), the egress's DN colloc credit stays 0, and the egress colloc FIFO is stuck.

Cause and effect: **TGR FIFO overflow → egress message lost → colloc credit never returned → egress FIFO never drains → egress slot assert fails.** The egress logic itself is correct.

### Root cause: TGR FIFO depth below the credit budget

TGR FIFOs are never back-pressured (`up_ready_out = dn_ready_out = 1`, `cms/cms_tgr.sv:63-64`); only the senders' credits bound them. Credits are kept **per destination row**, not per FIFO, so one source can aim all of its credits at a single TGR FIFO.

Max messages that can be in the D1 col0 row1 TGR colloc-right FIFO at once:

| Sender | Credit counter for row 1 | Max in colloc-right |
|---|---|---|
| Row 0 egress (`crs_bufferless` → `crs_egress`) | `CSB2EGRESS_credit_counter[1]` = 2 | 2 |
| Row 2 egress (`crs_top` → `crs_egress`) | `CSB2EGRESS_credit_counter[1]` = 2 | 2 |
| Row 3 egress (`crs_bufferless` → `crs_egress`) | `CSB2EGRESS_credit_counter[1]` = 2 | 2 |
| Own egress colloc DN (agt1) | 1 | 1 |
| D1 col0 TA | never sends to its own row | 0 |
| **Total** | | **7 > depth 4** |

In the trace 5 credited messages were outstanding at t=70 (row 3 used both credits). The overflow was silent because `AST_no_wr_when_full` / `AST_no_dual_wr_when_almost_full` were commented out in `cms/dual_wr_fifo.sv`.

### Depth audit of every credit-fed FIFO ("more such depth errors")

Occupancy bound = all credits that can target the FIFO (same rule as #2).

| FIFO | Instance(s) | Depth (before) | Credit budget | Status |
|---|---|---|---|---|
| TGR colloc L/R + per-column | D1 col0 row1 | 4 | colloc-R/L 7, per-column 8 (own colloc up+dn) | **overflow – fixed here** |
| TGR colloc L/R + per-column | D2 hops 0/3/4/7 | 12 | 3 other SCMS × (egress 2 + TA 2) + 4 SCRS × 2 + own colloc 2 = **22**; colloc-R/L alone up to 21 | **overflow possible – fixed here** (D2 TAs send to SCMS hops and their credits refill since #12c) |
| TGR | D1 col1 row1, D3 cols 5/6 | 4 | own colloc only (1 up + 1 dn) = 2 | OK, unchanged |
| CSB (per side) | D2 SCRS hops 1/2/5/6 | `D2_CSB_BUFFER_DEPTH` = 24 (`mesh_top.sv:2618`) | 4 SCMS × (2+2) + 3 SCRS × 2 + own colloc 2 = 24 | OK (#2) |
| CSB (per side) | D1 col0 row2 | (NUM_ROWS+1)×2 = 10 (`mesh_top.sv:912`) | rows 0/1/3 egress 3×2 + own colloc 1 per side + TA 2 (counted since #13) = 9 | OK |
| TA per-row FIFO | all TAs | `MAX_TA_CREDITS_PER_TGR` = 4 | one source TGR per TA (folded hring), 4 TA credits | OK |
| ASF | D12 / D32 | `NUM_SRC_NODE*MAX_ASF_CREDITS_PER_TGR` = 2 (`mesh_top.sv:1278/1306`) | one source TGR per lane, 2 ASF credits | OK |
| Egress per-dst / colloc | all egresses | 2 | agent `ready` assumptions cap the total at 2 (`cms_egress.sv:70-80`) | OK |

The table is a static analysis. The FIFO overflow asserts in `cms/dual_wr_fifo.sv` / `mesh/sva/fifo.sv` stay commented out (as requested), so overflows still show up only indirectly (e.g. as slot liveness failures).

### Fix

| File | Line | Change | Why |
|------|------|--------|-----|
| `cms/cms_tgr.sv` | 74-76 | `TGR_BUFFER_DEPTH_EFF = IS_CMS_IN_D2 ? 22 : ((IS_CMS_IN_D1 && (MY_COLUMN == 0)) ? 8 : 4)` (was `IS_CMS_IN_D2 ? 12 : 4`), with a one-line derivation comment | each FIFO must hold every credit that can target the TGR. D2 = 3 other SCMS × (egress 2 + TA 2) + 4 SCRS × 2 + own colloc 2 = 22; D1 col0 = 3 rows × 2 + own colloc 2 = 8; D1 col1 / D3 stay 4 |

The values are literals, like the original (no new parameters). If `MAX_*_CREDITS_*` or `NUM_CRS` in `mesh_top.sv` change, these numbers must be recomputed.

> **Superseded by #16:** `TGR_BUFFER_DEPTH_EFF` has been removed. The TGR depth now comes from the existing `TGR_BUFFER_DEPTH` parameter, set per instance in `mesh_top.sv` from the credit parameters (D2 = 21, D1 col0 = 8, D1 col1 / D3 = 2). The D2 value 22 above counted the own colloc credits twice (see #16, Table B).

**Reverted (first version of this fix):** three new `cms_tgr` parameters (`MAX_TGR_CREDITS_PER_EGRESS`, `MAX_CSB_CREDITS_PER_EGRESS`, `MAX_CSB_CREDITS_PER_TA`) and their `cms_top.sv` connections; re-enabled `AST_no_wr_when_full` / `AST_no_dual_wr_when_almost_full` in `cms/dual_wr_fifo.sv` and `AST_no_wr_when_full` in `mesh/sva/fifo.sv`. All back to the original code.

**Scenarios ruled out:** D1 col1 / D3 TGRs keep depth 4 (budget 2). No credit counts or routing changed. `NUM_CRS = 2` (mesh_top.f) gives 4 SCRS + 4 SCMS hops, matching `is_scms_hop_d2`.

### Impact / follow-up

- **Formal cost:** D2 TGR FIFOs grow 12 → 22 and the D1 col0 TGR FIFOs 4 → 8, which adds state. If this becomes a convergence problem, the alternative is to lower the credits (e.g. split them per side) instead of growing the FIFOs – confirm the real RTL TGR depth and credit split with the design team.
- `gen_buf_full_cov` TGR covers (`COV_*_after_*_buffer_full`) now need more messages to fill a FIFO and will be deeper.
- Re-run: the D1 col0 row1 egress slot checks, all TGR/CSB slot checks, and the D2 TA/TGR checks.
- Minor, not changed: `dual_wr_fifo.sv:36-37` use blocking `=` for single writes inside the clocked block; should be `<=`.

---

## 16. ⚠️ MAJOR CHANGE – TGR / TA buffer depths re-derived per instance + hidden undriven `fifo_full` bit

**Trigger:** in the regression the TGR buffer-full covers (`COV_*_after_colloc_buffer_full` and `COV_*_after_noncolloc_buffer_full`) were covered in about 5 cycles. That is too few messages to fill any FIFO legally, so something was hidden.

**Constraints followed:** no new module parameters (the existing `cms_top`/`cms_tgr` parameter `TGR_BUFFER_DEPTH` is used); FIFO overflow asserts stay commented out; no credit counters or routing changed.

### What was hidden (root cause of the ~5-cycle covers)

1. **Undriven `fifo_full[MY_COLUMN]` (real bug).** `fifo_full`, `fifo_empty`, `fifo_almost_empty` and `fifo_rd_data` are vectors `[COL_END_ID:COL_START_ID]`. The generate loop built a `tgr_fifo_per_diff_dst` for every `colid != MY_COLUMN`; for `colid == MY_COLUMN` it built the two colloc FIFOs, which drive *their own* signals (`fifo_colloc_*`). So bit `MY_COLUMN` of `fifo_full` / `fifo_rd_data` / `fifo_almost_empty` was **never driven**. Only `fifo_empty[MY_COLUMN]` had a stray tie-off (old line 115).
   - JasperGold treats an undriven net as a **free input**, so it can be 1 in any cycle.
   - The non-colloc full covers use `(|fifo_full)`, so they were "covered" by toggling the free bit: a false cover, not real congestion.
   - The colloc-full cover at D1 col0 hitting early was legitimate (depth 4 with a budget of 7, the #15 overflow).
2. **Depth was a guess inside `cms_tgr`** (`TGR_BUFFER_DEPTH_EFF`), applied identically to colloc and per-column FIFOs, instead of the worst-case credit budget of each instance. The `TGR_BUFFER_DEPTH` parameter that `mesh_top` already passes was ignored.
3. **ASF-column FIFOs were dead state.** `ASM_dst_col_not_asf` / `ASM_ta_col_not_asf` (`cms/egress_global_routing_cns.sv:113/133`) forbid any message with `dst_col` or `ta_col` equal to an ASF column (2 or 4), but a full per-column FIFO was still built for those columns in every TGR.
4. **D3 TA depth 12** (`NUM_COLS_D32*MAX_TA_CREDITS_PER_TGR`) has no basis: one TGR feeds each TA FIFO with at most `MAX_TA_CREDITS_PER_TGR` = 4 credits.

### Sizing rule

TGR and CSB FIFOs are **never back-pressured** (`up_ready_out = dn_ready_out = 1`, `cms_tgr.sv:62-63`). Senders hold credits **per destination row**, not per FIFO. So each FIFO must hold **every credit that can target that one FIFO**. A shared or cumulative depth across FIFOs is not safe: all credits can land in the same FIFO.

Credit parameters (`mesh_top.sv:20-29`): `MAX_TGR_CREDITS_PER_EGRESS`=2, `MAX_CSB_CREDITS_PER_EGRESS`=2, `MAX_CSB_CREDITS_PER_TA`=2, `MAX_TA_CREDITS_PER_TGR`=4. Topology: `NUM_ROWS`=4, `NUM_FULL_RING`=8, `NUM_ROWS_IN_D2`=2, `NUM_CRS`=2 (4 SCRS hops 1/2/5/6, 4 SCMS hops 0/3/4/7).

### Table A – depths in use before #16

| Block | Instance(s) | Colloc L/R FIFO | Per-column FIFO | Worst-case need (colloc / per-col) | Status |
|---|---|---|---|---|---|
| TGR | D1 col0 row1 | 8 (#15; originally 4) | 8 (orig. 4) | 7 / 8 | OK after #15 (orig. overflow) |
| TGR | D1 col1 row1 | 4 | 4 | 1 / 2 | oversized |
| TGR | D2 hops 0/3/4/7 | 22 (#15; originally 12) | 22 (orig. 12) | 21 / 16 | oversized by 1 (orig. overflow) |
| TGR | D3 cols 5/6 row1 | 4 | 4 | 1 / 2 | oversized |
| TGR | ASF columns (2, 4) in every TGR | – | 4 / 22 / 8 | 0 (assumed away) | dead state |
| TGR | `fifo_*[MY_COLUMN]` | – | **undriven** | – | **bug (free input)** |
| TA | D1 cols 0/1, D2 | – | 4 | 4 | OK |
| TA | D3 cols 5/6 | – | 12 | 4 (no traffic in practice: no vring) | oversized |
| CSB | D1 col0 row2 | – | 10 | 9 | OK (unchanged) |
| CSB | D2 SCRS | – | 24 | 23–24 | OK (unchanged, #2) |
| ASF / Egress | all | – | 2 | 2 | OK (unchanged) |

### Table B – corrected depths (applied)

| Block | Instance(s) | New depth | Derivation |
|---|---|---|---|
| TGR | D1 col0 row1 | **8** | colloc-R/L: rows 0/2/3 egress × `MAX_CSB_CREDITS_PER_EGRESS` (3×2) + own colloc 1 = 7. Per-column (col3 → D2): 3 rows × 2 + own egress `MAX_TGR_CREDITS_PER_EGRESS` 2 = 8. One depth for all FIFOs = max = `(NUM_ROWS-1)*MAX_CSB_CREDITS_PER_EGRESS + MAX_TGR_CREDITS_PER_EGRESS` = 8 |
| TGR | D1 col1 row1 | **2** | No vring in col1, so only its own egress feeds the TGR: colloc-R/L 1 each (1 up + 1 dn); per-column col3 = 2. `MAX_TGR_CREDITS_PER_EGRESS` = 2 |
| TGR | D2 hops 0/3/4/7 | **21** | colloc-R/L: 3 other SCMS × (egress 2 + TA 2) = 12, + 4 SCRS × egress 2 = 8, + own colloc 1 (half of `MAX_TGR_CREDITS_PER_EGRESS`, one per side) = **21**. Per-column worst case 16. Expression: `(NUM_FULL_RING-NUM_ROWS_IN_D2*NUM_CRS-1)*(MAX_TGR_CREDITS_PER_EGRESS+MAX_CSB_CREDITS_PER_TA) + NUM_ROWS_IN_D2*NUM_CRS*MAX_CSB_CREDITS_PER_EGRESS + (MAX_TGR_CREDITS_PER_EGRESS>>1)`. #15 used 22 because it counted both own colloc credits in one FIFO; the up credit goes to colloc-left, the dn credit to colloc-right |
| TGR | D3 cols 5/6 row1 | **2** | Same as D1 col1 (no vring, own egress only) |
| TGR | ASF columns | **no FIFO** (outputs tied: `full=0`, `empty=1`, `almost_empty=0`, `rd_data=0`) | Columns are forbidden by `ASM_dst_col_not_asf` / `ASM_ta_col_not_asf`, so `fifo_wr_en` for them is always 0 |
| TGR | `fifo_*[MY_COLUMN]` | **tied off** (same values) | Own-column traffic uses only the colloc FIFOs; the per-column slot must be driven so it is not a free input |
| TA | D3 cols 5/6 | **4** (`MAX_TA_CREDITS_PER_TGR`) | Kept equal to the TA credit count, like every other TA; was 12 |
| TA / CSB / ASF / Egress | others | unchanged | Already match the worst case (Table A) |

### How the colloc and per-column depths are calculated

The full derivation is in `FV_change_table.md`, section **"#16 – How the colloc and per-column depths are calculated"**. Summary:

- **Colloc FIFOs** hold messages whose final destination is this TGR's own node. They are split by `src_agt`: 1 → colloc-right, 0 → colloc-left.
- **Per-column FIFOs** hold messages leaving this node on the hring towards column `colid` (`ta_col` if a turn is pending, else `dst_col`).
- **Rule:** depth needed by one FIFO = sum of all credits, from every sender, that can produce a message landing in that FIFO. Credits are per destination row, and the TGR never back-pressures.
- **Own egress colloc credits** (1 up + 1 dn) count 1 in each colloc FIFO (up → left, dn → right), but 2 in a per-column FIFO, because both paths can carry messages to the same column.

| TGR instance | Colloc need | Per-column need | `TGR_BUFFER_DEPTH` = max |
|---|---|---|---|
| D1 col0 | rows 0/2/3 egress 3×2 + own 1 = **7** | rows 0/2/3 egress 3×2 + own 2 = **8** | **8** |
| D1 col1, D3 cols 5/6 | own 1 | own 2 | **2** |
| D2 hops 0/3/4/7 | 3 SCMS egress × 2 + 3 SCMS TA × 2 + 4 SCRS egress × 2 + own 1 = **21** | 3 SCMS egress × 2 + 4 SCRS egress × 2 + own 2 = **16** (TAs: 0, turned traffic ends in D2) | **21** |

One depth is used for all three FIFOs of a TGR because they share the single `TGR_BUFFER_DEPTH` parameter (no new parameters allowed).

### Changes (file / line / what / why)

| File | Line (after edit) | Change | Why |
|---|---|---|---|
| `cms/cms_tgr.sv` | ~74-76 (old) | **Removed** `localparam TGR_BUFFER_DEPTH_EFF = IS_CMS_IN_D2 ? 22 : ((IS_CMS_IN_D1 && MY_COLUMN==0) ? 8 : 4)` and its comment | A per-domain guess; the depth now comes from `mesh_top` per instance through the existing `TGR_BUFFER_DEPTH` parameter (L11) |
| `cms/cms_tgr.sv` | ~115 (old) | **Removed** `assign fifo_empty[MY_COLUMN] = 1'b1;` | Moved into the own-column generate branch together with the other three tie-offs (avoids a double driver) |
| `cms/cms_tgr.sv` | 212-213 | `if ((colid != MY_COLUMN) && (colid != NUM_COLS_D1) && (colid != (NUM_COLS_D1+NUM_COLS_D2+1)))` (was `if (colid != MY_COLUMN)`), plus a one-line comment | Do not build per-column FIFOs for the ASF columns 2 and 4 (unreachable by assumption): less state |
| `cms/cms_tgr.sv` | 216 | `tgr_fifo_per_diff_dst .DEPTH (TGR_BUFFER_DEPTH)` (was `TGR_BUFFER_DEPTH_EFF`) | Per-instance credit budget |
| `cms/cms_tgr.sv` | 229-234 | **New** `else if (colid != MY_COLUMN)` branch: `fifo_rd_data='0`, `fifo_full=0`, `fifo_empty=1`, `fifo_almost_empty=0` | Drive the ASF-column slots, which are still read by the arbiters and covers |
| `cms/cms_tgr.sv` | 236-240 | **New** tie-offs of the same four signals at `colid == MY_COLUMN` in the `else` (colloc) branch, with a one-line comment | **Fixes the undriven `fifo_full[MY_COLUMN]` / `fifo_rd_data[MY_COLUMN]` / `fifo_almost_empty[MY_COLUMN]`** that made `\|fifo_full` covers hit in ~5 cycles |
| `cms/cms_tgr.sv` | 244, 259 | `tgr_fifo_per_colloc_right_dst` / `_left_dst` `.DEPTH (TGR_BUFFER_DEPTH)` (was `TGR_BUFFER_DEPTH_EFF`) | Per-instance credit budget |
| `mesh/sva/mesh_top.sv` | 617-619 | D1 SCMS row1 `cms_top`: `.TGR_BUFFER_DEPTH ((colid == 0) ? ((NUM_ROWS-1)*MAX_CSB_CREDITS_PER_EGRESS + MAX_TGR_CREDITS_PER_EGRESS) : MAX_TGR_CREDITS_PER_EGRESS)` → col0 = 8, col1 = 2, plus comment | Table B, D1 rows |
| `mesh/sva/mesh_top.sv` | 1034-1035 | D1-side D2 SCMS `cms_top`: `.TGR_BUFFER_DEPTH (<D2 expression>)` = 21, plus comment | Table B, D2 row |
| `mesh/sva/mesh_top.sv` | 1840-1842 | D3 SCMS `cms_top`: `.TGR_BUFFER_DEPTH (MAX_TGR_CREDITS_PER_EGRESS)` = 2 and `.TA_BUFFER_DEPTH (MAX_TA_CREDITS_PER_TGR)` = 4 (was `NUM_COLS_D32*MAX_TA_CREDITS_PER_TGR` = 12), plus comment | Table B, D3 rows |
| `mesh/sva/mesh_top.sv` | 2025-2026 | D3-side D2 SCMS `cms_top`: `.TGR_BUFFER_DEPTH (<D2 expression>)` = 21, plus comment | Table B, D2 row |

The generate is still one `if / else if / else` construct, so the hierarchical names of the existing FIFOs (`genblk1[c].genblk1.tgr_fifo_per_diff_dst`, `...tgr_fifo_per_colloc_right_dst`, `...tgr_fifo_per_colloc_left_dst`) are unchanged. `dual_wr_fifo` explicitly supports `DEPTH == 2` (`dual_wr_fifo.sv` wrap logic) and non-power-of-two depths (explicit wrap compare).

### Scenarios ruled out / not changed

- **Routing-unreachable per-column FIFOs (option 3b) not removed.** Example: a D2 hop-3 TGR never sends to col 0. Removing these would need the D2 pivot map hard-coded in `cms_tgr`, which is risky if routing constraints change. They are only state, not a correctness issue.
- **No shared or cumulative depth** (e.g. 24 across all TGR FIFOs): unsafe, because credits are per destination row and every credit can land in one FIFO.
- **CSB, ASF and egress depths unchanged:** they already match the worst case (Table A).
- **D1 col1 TA** left at 4: it carries no turn traffic, but 4 equals the credit count and matches every other TA.
- **Overflow asserts** in `cms/dual_wr_fifo.sv` / `mesh/sva/fifo.sv` stay commented out, as requested. An undersized FIFO will still show up only indirectly (slot liveness).
- **Credit counters, routing, the ASF and the egress** are not touched.

### Verification

- `slang` on `cms_tgr` for every instance class: D1 col0 (depth 8), D1 col1 (2), D2 hop 7 (21), D2 hop 3 (21), D3 col5 (2). Clean except the pre-existing `common/rr_arb.sv:82` error.
- A full `mesh_top` `slang` elaboration is blocked by pre-existing errors (`cms_top.sv` macro / typedef order, `mesh_top_properties.sv` use-before-declare); none relate to this change.

### Impact

- **The `COV_*_after_noncolloc_buffer_full` covers are now meaningful.** They can no longer be hit through a free input; expect them much deeper or bounded at D1 col0 and D2.
- **The colloc-full covers** now need 8 (D1 col0) or 21 (D2) messages in one FIFO, so expect them deeper.
- **State reduction:** D1 col1 / D3 TGR FIFOs 4 → 2. one ASF-column FIFO removed per TGR (col 2 for D1 / D2-top, col 4 for D2-bottom / D3). D2 FIFOs 22 → 21. D3 TA 12 → 4 per row FIFO.
- **If any per-column full cover still hits within a few cycles**, send me the instance name: it would point to another undriven or free signal.
- **Re-run:** all TGR buffer-full covers, all TGR / TA / egress slot checks, D1 col0 and D2 TA `fwd_prog`, and the #15 egress colloc-DN slot check.

---

## 17. TGR buffer-full covers still bounded after #16 – why each one cannot (or can hardly) be hit

**Source:** cover regression after fixes #1–#16 (no FSDB). **No code change**; this item records the reason for each bounded entry.

**Bounded entries reported** (engine, bound, time in s):
```
COV_right_valid_out_after_colloc_buffer_full     Bmcustom1 19   10692.8
COV_left_valid_out_after_colloc_buffer_full      Bmcustom1 22    6678.9
COV_left_valid_out_after_noncolloc_buffer_full   Bmcustom1 16    3878.0
COV_right_valid_out_after_colloc_buffer_full     Htcustom2 26   38455.0
COV_left_valid_out_after_colloc_buffer_full      Htcustom2 23   21221.8
COV_right_valid_out_after_noncolloc_buffer_full  Htcustom2 17     763.9
COV_left_valid_out_after_noncolloc_buffer_full   Bmcustom1 17    1333.7
COV_right_valid_out_after_colloc_buffer_full     Htcustom2 25   29249.9
COV_left_valid_out_after_colloc_buffer_full      Htcustom2 21    5449.9
COV_right_valid_out_after_noncolloc_buffer_full  Htcustom2 17    1149.8
COV_left_valid_out_after_noncolloc_buffer_full   Bcustom4  21  127262.6
COV_right_valid_out_after_colloc_buffer_full     Htcustom2 24   21683.9
COV_left_valid_out_after_colloc_buffer_full      Htcustom2 27   11559.4
COV_right_valid_out_after_noncolloc_buffer_full  Bmcustom1 18    3460.4
COV_left_valid_out_after_noncolloc_buffer_full   Bmcustom1 18    3389.1
COV_right_valid_out_after_colloc_buffer_full     Htcustom2 24   19632.5
COV_left_valid_out_after_colloc_buffer_full      Htcustom2 26   32220.6
COV_right_valid_out_after_noncolloc_buffer_full  Bcustom4  21  141550.6
COV_left_valid_out_after_noncolloc_buffer_full   Bmcustom1 17     943.8
```

**Instance mapping:** the report has no instance paths, so the mapping is inferred.
- `gen_buf_full_cov` exists only in 5 TGRs (D1 col0 and D2 hops 0/3/4/7), each with 4 covers, i.e. 20 covers in total.
- The first group has only 3 entries. The missing one, `COV_right_valid_out_after_noncolloc_buffer_full`, is exactly the one the analysis below says is reachable at D1 col0, so it was most likely covered.
- The remaining 16 entries are the 4 D2 TGRs.
- **To confirm:** check the instance paths in the report.

### Background needed for every reason

1. **The covers** (`cms/cms_tgr.sv`, `gen_buf_full_cov`) require, in the same cycle:
   - a full FIFO: `fifo_colloc_right_full`, `fifo_colloc_left_full`, or `\|fifo_full` for the per-column FIFOs;
   - **and** a message leaving on that side: `right/left_valid_out && right/left_ready_in`.
2. **Credit budget:** the TGR never back-pressures, so the only limit on how many messages it holds is the credits the senders hold **towards this TGR's row/hop**. That is one shared pool for all FIFOs of the TGR.
3. **A message keeps its credit until it actually leaves the TGR.** The outgoing message in the cover cycle is still in its FIFO (not yet popped) and still holds its credit.
4. **Which FIFO can drive each output** (`fifo_right_req_valid[COL_END_ID:MY_COLUMN]`, `fifo_left_req_valid[MY_COLUMN:COL_START_ID]`):

| TGR | Left output can come from | Right output can come from |
|---|---|---|
| D1 col0 (cols 0..3, `MY_COLUMN` = 0) | colloc-left only | colloc-right, FIFO[1], FIFO[3] |
| D2 hops 0/7 (cols 0..3, `MY_COLUMN` = 3) | colloc-left, FIFO[0], FIFO[1] | colloc-right only |
| D2 hops 3/4 (cols 3..6, `MY_COLUMN` = 3) | colloc-left only | colloc-right, FIFO[5], FIFO[6] |

5. **Counting rule:**

| Outgoing message comes from | Messages needed (each needs a credit) |
|---|---|
| The same FIFO that is full | depth |
| A different FIFO | depth + 1 |

6. **Depths and budgets** (from #16; `TGR_BUFFER_DEPTH` = max of the two needs, because all three FIFOs share one parameter):

| TGR | `TGR_BUFFER_DEPTH` | Max colloc-L/R occupancy | Max per-column occupancy | Total credit pool |
|---|---|---|---|---|
| D1 col0 | 8 | 7 (rows 0/2/3 × 2 + own 1) | 8 (rows 0/2/3 × 2 + own up 1 + own dn 1) | 8 |
| D2 hops 0/3/4/7 | 21 | 21 (3 SCMS egress × 2 + 3 SCMS TA × 2 + 4 SCRS egress × 2 + own 1) | 16 (3 SCMS egress × 2 + 4 SCRS egress × 2 + own 2; turned TA traffic never enters a per-column FIFO, its destination is in D2) | 22 |

### Reason for every bounded entry

**D1 col0 TGR** (first group, 3 entries)

| # | Cover | Bound | Needs | Budget | Verdict | Reason |
|---|---|---|---|---|---|---|
| 1 | `COV_right_valid_out_after_colloc_buffer_full` | 19 | colloc-right = 8 | max 7 | **Never hit** | Only rows 0/2/3 (2 credits each, all `src_agt = 1`) and the own dn colloc credit (1) can write colloc-right. The own up credit goes to colloc-left, and the TA never sends to its own row. 7 < 8 |
| 2 | `COV_left_valid_out_after_colloc_buffer_full` | 22 | colloc-left = 8 | max 7 | **Never hit** | Same as #1 with `src_agt = 0` and the own up credit. 7 < 8 |
| 3 | `COV_left_valid_out_after_noncolloc_buffer_full` | 16 | FIFO[3] = 8 **plus** one colloc-left message leaving | pool 8 | **Never hit** | The left output at col0 can only come from colloc-left (a different FIFO), so 8 + 1 = 9 messages are needed. Filling FIFO[3] uses the whole pool (rows 6 + own up 1 + own dn 1), so no credit is left for a colloc-left message. 9 > 8 |
| – | `COV_right_valid_out_after_noncolloc_buffer_full` | – | FIFO[3] = 8, its own head leaving on the right | pool 8 | Reachable (not in the bounded list) | The right output can be the head of the full FIFO[3] itself, so 8 messages are enough. 8 ≤ 8 |

**D2 TGRs, hops 0/3/4/7** (4 groups × 4 entries = 16)

| # | Cover | Bounds (4 instances) | Needs | Budget | Verdict | Reason |
|---|---|---|---|---|---|---|
| 4–7 | `COV_right_valid_out_after_noncolloc_buffer_full` | 17, 17, 18, 21 | a per-column FIFO = 21 | max 16 | **Never hit** | Only egress traffic leaving D2 enters a per-column FIFO: 3 other SCMS × 2 + 4 SCRS × 2 + own 2 = 16 < 21. At hops 0/7 it is impossible for a second reason too: the right output can only come from colloc-right, which needs a further 21 + 1 messages |
| 8–11 | `COV_left_valid_out_after_noncolloc_buffer_full` | 17, 21, 18, 17 | a per-column FIFO = 21 | max 16 | **Never hit** | Same: 16 < 21. At hops 3/4 the left output can only come from colloc-left, which needs a further message |
| 12–15 | `COV_right_valid_out_after_colloc_buffer_full` | 26, 25, 24, 24 | colloc-right = 21, its own head leaving on the right | max 21 | **Reachable but very deep** | See "Why the D2 colloc covers are so deep" |
| 16–19 | `COV_left_valid_out_after_colloc_buffer_full` | 23, 21, 27, 26 | colloc-left = 21, its own head leaving on the left | max 21 | **Reachable but very deep** | Same |

### Why the D2 colloc covers are so deep

To fill one D2 colloc FIFO, **every** credit that can target it must be inside it in the same cycle:
- all 3 other SCMS egresses and all 4 SCRS egresses have both credits towards this hop outstanding, all with the same `src_agt`;
- all 3 other D2 TAs have 2 turned messages each in it. Each starts in D1/D3 and travels egress → D1/D3 TGR → ASF (2 credits) → hring → D2 TA → D2 ring → this TGR;
- the own egress colloc message for this side is in it;
- the FIFO cannot drain at all while it fills, then exactly its head is sent out.

At most 2 messages enter per cycle (up + dn), and the TA path alone takes many cycles. So the shortest trace is far beyond the bounds reached (21–27). With 21-deep FIFOs in 4 TGRs the state space is very large.

### Why the tool reports "bounded" and not "unreachable"

Proving the 11 "never hit" covers needs an invariant that links the credit counters in other modules (egress, CRS, TA) to the number of entries in the TGR FIFOs. Induction does not find this invariant on its own, so the engines keep searching deeper and report a bound. This is the same situation as the `symb_msg_in` covers in #11. A bound of 16–27 only means "no trace up to that depth"; it is not evidence of a design problem.

### Summary

| Category | Entries | Reason |
|---|---|---|
| Never hit: colloc depth > colloc credits | 2 (D1 col0 colloc R/L) | 7 < 8 |
| Never hit: full FIFO + outgoing message from another FIFO > credit pool | 1 (D1 col0 left non-colloc) | 8 + 1 > 8 |
| Never hit: per-column depth > per-column credits | 8 (D2 non-colloc R/L) | 16 < 21 |
| Reachable but very deep | 8 (D2 colloc R/L) | needs all 21 credits in one FIFO at once |
| **Total** | **19** | |

**Root cause of the "never hit" entries:** all three FIFOs of a TGR share one `TGR_BUFFER_DEPTH`, which is set to the larger of the colloc and per-column needs (#16). The FIFO kind with the smaller need can therefore never fill. This is expected and safe: the FIFOs are big enough, which is what #16 was for. It does not point to a model bug.

### Options (not applied)

1. **Never-hit covers (11):** generate them only where they can be hit:
   - D1 col0: keep only `COV_right_valid_out_after_noncolloc_buffer_full`;
   - D2: drop the non-colloc pair.

   Or keep them and treat these entries as expected-unreachable.
2. **D2 colloc covers (8):** keep them, and either accept "bounded" with the reason above or give them more depth and time.
3. **Separate colloc and per-column depths:** this would make "full" reachable for both kinds, but it needs a second parameter, which was ruled out (no new parameters).

---

## 18. FIFO maps – TGR and CSB buffers: how many, how deep, what they hold

**Source:** code and assumption review after #17. **No code change.**

### 18a. TGR FIFO map – how many FIFOs each TGR has, their depth, what they hold, which are dead

#### How a TGR builds and fills its FIFOs (`cms/cms_tgr.sv`)

- **Column range** of the hring the TGR drives: D1 = 0..3 (ASF col 2); D2 D1-side (hops 0/7) = 0..3 (ASF col 2); D2 D3-side (hops 3/4) = 3..6 (ASF col 4); D3 = 3..6 (ASF col 4).
- **FIFOs built** (lines 213–275): `tgr_fifo_per_colloc_left_dst` + `tgr_fifo_per_colloc_right_dst` for `MY_COLUMN`, and one `tgr_fifo_per_diff_dst` for every other column in the range **except the ASF column** (tied off, #16). So every TGR has **4 FIFOs**.
- **All FIFOs of one TGR share one depth** (`TGR_BUFFER_DEPTH`, set per instance in `mesh/sva/mesh_top.sv`).
- **Which messages reach a TGR** (`cms/cms_top.sv:503/649`): a vring message enters the TGR whose hop/row equals `ta_row` if a turn is still pending, else `dst_row`.
- **Which FIFO it goes into** (`cms/cms_tgr.sv:128–131`, `204–206`):
  - effective column = `ta_col` if a turn is still pending (`ta_valid && !ta_used`), else `dst_col`;
  - effective column == `MY_COLUMN` → colloc FIFO (right if `src_agt == 1`, left if `src_agt == 0`);
  - otherwise → per-column FIFO of that column.

#### TGR depths and why (`TGR_BUFFER_DEPTH`, `mesh/sva/mesh_top.sv`)

The TGR never back-pressures (`up/dn_ready_out = 1`), so a FIFO must hold every message that the outstanding credits can put into it. All FIFOs of one TGR share one depth, so the depth is set by the FIFO kind with the **largest** credit pool (rule from #16). Parameters: `NUM_ROWS = 4`, `NUM_CRS = 2` (mesh_top.f), `NUM_ROWS_IN_D2 = 2`, `NUM_FULL_RING = 8`, `MAX_TGR_CREDITS_PER_EGRESS = 2`, `MAX_CSB_CREDITS_PER_EGRESS = 2`, `MAX_CSB_CREDITS_PER_TA = 2`.

| TGR | Formula (mesh_top line) | Depth | Max colloc-L/R occupancy | Max live per-column occupancy | Which FIFO sets the depth |
|---|---|---|---|---|---|
| D1 col0 | `(NUM_ROWS-1)*MAX_CSB_CREDITS_PER_EGRESS + MAX_TGR_CREDITS_PER_EGRESS` = 3 × 2 + 2 (619) | **8** | 7 = rows 0/2/3 CRS egress × 2 + own egress 1 (only the credit of the matching agent side) | 8 (FIFO[3]) = rows 0/2/3 CRS egress × 2 + own egress up 1 + dn 1 | FIFO[3] |
| D1 col1 | `MAX_TGR_CREDITS_PER_EGRESS` = 2 (619) | **2** | 1 (own egress, one agent side) | 2 (FIFO[3]) = own up 1 + dn 1 | FIFO[3] |
| D2 hops 0/7/3/4 | `(NUM_FULL_RING - NUM_ROWS_IN_D2*NUM_CRS - 1)*(MAX_TGR_CREDITS_PER_EGRESS + MAX_CSB_CREDITS_PER_TA) + NUM_ROWS_IN_D2*NUM_CRS*MAX_CSB_CREDITS_PER_EGRESS + (MAX_TGR_CREDITS_PER_EGRESS>>1)` = 3 × (2 + 2) + 4 × 2 + 1 (1035, 2026) | **21** | 21 = 3 other SCMS × (egress 2 + TA 2) + 4 SCRS egress × 2 + own egress 1 | 16 = 3 other SCMS egress × 2 + 4 SCRS egress × 2 + own up 1 + dn 1 (no TA traffic: turned traffic is always colloc) | colloc |
| D3 col5/col6 | `MAX_TGR_CREDITS_PER_EGRESS` = 2 (1841) | **2** | 1 (own egress, one agent side) | 2 (FIFO[3]) = own up 1 + dn 1 | FIFO[3] |

Consequences (used in #17): at D1 col0 the colloc FIFOs can never fill (7 < 8); at D2 the per-column FIFOs can never fill (16 < 21); D1 col1 / D3 have no CRS rows, so only the node's own 2 credits reach them. **Superseded by 18f:** colloc and per-column now have separate depths.

#### Routing assumptions that decide which FIFOs are live (`cms/egress_d1_to_d2_cns.sv`, the file in `mesh/scripts/mesh_top.f`)

| Assumption | Line | Effect |
|---|---|---|
| `ASM_d1_dst_not_dummy_col` (D1 col0, also binds the col0 CRS) | 141 | col0 sources never target col1 |
| `ASM_d1_col1_dst_not_col0` | 192 | col1 never targets col0 |
| `ASM_d1_ta_col_is_d2`, `ASM_d3_ta_col_is_d2` | 213, 351 | D1/D3 turns always pivot in D2: `ta_col == dst_col == 3` |
| `ASM_d1_dst_not_d3` | 245 | D1 never targets D3 |
| `ASM_d2_to_d1_wo_ta_col0/col1/col5/col6` | 261–285 | D2 → col0 exits at hop 7, col1 at hop 0, col5 at hop 3, col6 at hop 4 (`dst_row` = exit hop) |
| `ASM_d2_ta_row_dst_col0`, `ASM_d2_ta_col_dst_col0` | 305, 314 | D2 → col0 with a turn: `ta_row == 7`, `ta_col == 0` (still hop 7, FIFO[0]) |
| `ASM_d2_ta_row_dst_col1` | 323 | D2 → cols 1/5/6: never a turn |
| `ASM_d3_col1_to_col2_not_possible` / `ASM_d3_col2_to_col1_not_possible` | 386, 408 | col5 never targets col6 and vice versa |
| `ASM_d1_d3_dst_col_own_or_d2` (D1/D3 SCMS) | 430 | D1/D3 SCMS target only their own column or col 3 |

#### FIFO map per TGR

| TGR (instance) | `MY_COLUMN` | Depth | FIFO | Live? | What it holds |
|---|---|---|---|---|---|
| **D1 col0 row1** (`D1_SCMS_COL[0]`) | 0 | 8 | colloc-L / colloc-R | live | D1 col0 traffic to the row-1 agents: CRS rows 0/2/3 (2 credits each) + own egress (1) → max 7 |
| | | | FIFO[3] | live | D1 col0 → D2 (with or without turn; turns pivot at col 3): CRS rows 0/2/3 + own up/dn → max 8 |
| | | | FIFO[1] | **dead** | col0 never targets col1, `ta_col` is never 1; col0 and col1 are on separate 3-node hrings (`D12_HRING`, `mesh_top.sv:1450`) |
| **D1 col1 row1** (`D1_SCMS_COL[1]`) | 1 | 2 | colloc-L / colloc-R | live | own egress to its own agents (`dst_row == 1`) |
| | | | FIFO[3] | live | own egress → D2 (shares the 2 own credits with colloc) |
| | | | FIFO[0] | **dead** | col1 never targets col0 |
| **D2 hop 0** (`D1_SIDE_D2_SCMS_ROW[0]`) | 3 | 21 | colloc-L / colloc-R | live | D2 egress traffic to hop 0 + traffic from D1/D3 turned by the other D2 TAs + own egress → max 21 |
| | | | FIFO[1] | live | D2 → D1 col1 (exit hop 0, no turn) → max 16 |
| | | | FIFO[0] | **dead** | D2 → col0 always goes to hop 7 (`dst_row`/`ta_row` = 7) |
| **D2 hop 7** (`D1_SIDE_D2_SCMS_ROW[1]`) | 3 | 21 | colloc-L / colloc-R | live | same as hop 0 |
| | | | FIFO[0] | live | D2 → D1 col0, with or without a turn at the D1 col0 TA → max 16 |
| | | | FIFO[1] | **dead** | D2 → col1 always goes to hop 0 |
| **D2 hop 3** (D3-side D2 SCMS) | 3 | 21 | colloc-L / colloc-R | live | same as hop 0 |
| | | | FIFO[5] | live | D2 → D3 col5 (exit hop 3, no turn) → max 16 |
| | | | FIFO[6] | **dead** | D2 → col6 always goes to hop 4 |
| **D2 hop 4** (D3-side D2 SCMS) | 3 | 21 | colloc-L / colloc-R | live | same as hop 0 |
| | | | FIFO[6] | live | D2 → D3 col6 (exit hop 4, no turn) → max 16 |
| | | | FIFO[5] | **dead** | D2 → col5 always goes to hop 3 |
| **D3 col5 row1** (`D3_SCMS_COL[1]`) | 5 | 2 | colloc-L / colloc-R | live | own egress to its own agents (D3 intra = same row and column) |
| | | | FIFO[3] | live | own egress → D2 (shares the 2 own credits with colloc) |
| | | | FIFO[6] | **dead** | col5 never targets col6 |
| **D3 col6 row1** (`D3_SCMS_COL[2]`) | 6 | 2 | colloc-L / colloc-R | live | own egress to its own agents |
| | | | FIFO[3] | live | own egress → D2 |
| | | | FIFO[5] | **dead** | col6 never targets col5 |

Notes:
- Traffic turned by a D2 TA always has `dst_col == 3` and `ta_used == 1`, so at a D2 TGR it only ever goes to a colloc FIFO, never to a per-column FIFO.
- The comment "D1 col1 / D3 TGR only sees own-egress colloc traffic" in `cms_tgr.sv` refers to the egress's own-row (colloc) **credits**, not the colloc **FIFOs**: FIFO[3] in those TGRs is live and is fed with the same credits.
- D2 → D1 traffic without a turn sinks at the D1 destination bridge straight off the hring; D2 → D1 col0 traffic with a turn is put on the D1 col0 vring by the col0 TA towards rows 0/2/3. Neither enters the D1 col0 TGR.

#### Dead FIFOs (written by nothing, always empty)

| TGR | Dead FIFO | Depth |
|---|---|---|
| D1 col0 | FIFO[1] | 8 |
| D1 col1 | FIFO[0] | 2 |
| D2 hop 0 | FIFO[0] | 21 |
| D2 hop 7 | FIFO[1] | 21 |
| D2 hop 3 | FIFO[6] | 21 |
| D2 hop 4 | FIFO[5] | 21 |
| D3 col5 | FIFO[6] | 2 |
| D3 col6 | FIFO[5] | 2 |

**Impact:**
- No functional effect. Like the ASF-column FIFOs removed in #16, they are pure dead state: 4 × 21 + 8 + 4 × 2 = 100 unused FIFO entries.
- No change to the #17 verdicts. `\|fifo_full` in the non-colloc covers only ORs in FIFOs that can never fill (always 0), and the max count for the live per-column FIFOs (8 at D1 col0, 16 at D2) is unchanged.

**Option (not applied):** tie these slots off like the ASF columns, with no new parameter, by adding a per-instance condition to the `tgr_fifo_per_diff_dst` generate at `cms/cms_tgr.sv:213`. The condition keeps only the exit column(s) the instance can actually be routed to: D1 → 3; D3 → 3; D2 hop 0 → 1; hop 7 → 0; hop 3 → 5; hop 4 → 6.

### 18b. CSB FIFO map – how many FIFOs each CSB has, their depth, what they hold

#### How a CSB works (`cms/crs_csb.sv`)

- **What it accepts** (lines 50–51): a vring message with `dst_row == MY_CRS_ID && dst_col == MY_COLUMN`, i.e. one whose **final** destination is this CRS. It never back-pressures (`ready = valid && match`), so its occupancy is limited only by credits, like the TGR.
- **FIFOs**: 2, both `CSB_BUFFER_DEPTH` deep:

| FIFO | Written when | Drains to (`cms/crs_top.sv:226–231`) |
|---|---|---|
| `csb_fifo_left` (line 58) | `src_agt == 1` | `agt1_drop` |
| `csb_fifo_right` (line 78) | `src_agt == 0` | `agt0_drop` |

- **Why there is no per-column FIFO:** a CSB is a pure sink. Every message in it is already at its final node, and the only outputs are the two local agent drop ports (no hring, no ASF, no TA). The only choice left is *which agent*, which is the `src_agt` split. A CRS's outgoing traffic leaves through its egress on the vring to the SCMS row, where the TGR does the column routing (18a).

#### Which nodes have a CSB, and their depth

| Node | Instance (`mesh/sva/mesh_top.sv`) | CSB? | Depth |
|---|---|---|---|
| D1 col0 row0 / row3 | `crs_bufferless` (792) | **no** – vring messages go straight to the agents; credit returns tied to 0 (`cms/crs_bufferless.sv:200–204`) | – |
| D1 col0 row2 | `crs_top` (912) | yes, 2 FIFOs | (NUM_ROWS + NUM_CMS_PER_COL_D1) × MAX_CSB_CREDITS_PER_EGRESS = (4 + 1) × 2 = **10** |
| D2 SCRS hops 1, 2, 5, 6 | `crs_top` (2638), depth `D2_CSB_BUFFER_DEPTH` (2621) | yes, 2 FIFOs each | `D2_NUM_SCMS_HOPS*(MAX_TGR_CREDITS_PER_EGRESS + MAX_CSB_CREDITS_PER_TA) + (D2_NUM_SCRS_HOPS-1)*MAX_CSB_CREDITS_PER_EGRESS + 2*(MAX_CSB_CREDITS_PER_EGRESS>>1)` = 4 × (2 + 2) + 3 × 2 + 2 × 1 = **24** |
| D1 col1, D3, every SCMS | – | no CRS, so no CSB | – |

#### What each CSB holds (justification of the depth)

Like the TGR, the CSB never back-pressures, so the depth must cover every credit that can target it. Credits are not tied to `src_agt`, so in the worst case all of them land in **one** of the two FIFOs; each FIFO is therefore sized for the whole pool.

**D1 col0 row2 CSB (depth 10)**

| Source | Credits towards row 2 | Traffic |
|---|---|---|
| D1 col0 egress, rows 0 / 1 (CMS) / 3 | 3 × 2 = 6 | D1 col0 traffic with `dst_row == 2` |
| D1 col0 TA (row 1) | 2 | D2 → D1 col0 traffic turned at the col0 TA (`ASM_d2d1_ta_horizontal`: `dst_row != 1`) |
| own row-2 egress | 2 (1 up + 1 dn) | own traffic to its own agents |
| **total** | **10** | = depth |

**D2 SCRS CSB, hops 1 / 2 / 5 / 6 (depth 24)**

| Source | Credits towards this hop | Traffic |
|---|---|---|
| 4 SCMS egresses (hops 0, 3, 4, 7) | 4 × 2 = 8 | D2 traffic to this SCRS |
| 4 D2 TAs (hops 0, 3, 4, 7) | 4 × 2 = 8 | D1/D3 → D2 traffic turned onto the D2 ring with `dst_row` = this hop |
| 3 other SCRS egresses | 3 × 2 = 6 | D2 traffic to this SCRS |
| own egress | 2 (1 up + 1 dn) | own traffic to its own agents |
| **total** | **24** | = depth |

D1/D3 → D2 traffic **without** a turn never enters a D2 CSB: its `dst_row` is the pivot hop and it sinks at the D2 SCMS destination bridge straight off the hring (`cms/cms_top.sv:779–783`).

#### Live / dead

- **No dead CSB FIFOs.** Both agents can be the source in every case, so `csb_fifo_left` and `csb_fifo_right` are written in all 5 CSBs.
- **Depth = the whole credit pool.** Credits are not tied to `src_agt`, so in the worst case every message has the same `src_agt` and lands in one FIFO (`mesh_top.sv:2618`).
- **About 1 entry of headroom (not re-checked on the egress side):** the own-egress colloc credit appears to be per agent (`CSB2EGRESS_colloc_credit_return[0]` / `_up` for `src_agt == 0`, `[1]` / `_dn` for `src_agt == 1`, `cms/crs_csb.sv:143–148`). If so, only 1 own credit can land in each FIFO, so the most one FIFO can hold is 9 / 10 (D1) and 23 / 24 (D2). The FIFO can then never be full, but this is safe.
- **Checks:** the CSB has no buffer-full covers, only `csb_fwd_prog_safety` (`MAX_COUNT` = depth, line 421).

#### TGR vs CSB

| | TGR (SCMS) | CSB (CRS) |
|---|---|---|
| Role | turns vring traffic onto the hring | final sink |
| FIFOs | 4: colloc-L/R + 2 per-column | 2: left (agt1) / right (agt0) |
| FIFO chosen by | effective column (`dst_col` / `ta_col`), then `src_agt` for colloc | `src_agt` only |
| Output | hring (to ASF / TA / destination bridge) | local agent drop ports |
| Depths | D1 col0 8, D1 col1 / D3 2, D2 21 | D1 col0 row2 10, D2 SCRS 24 |
| Dead FIFOs | 8 per-column (18a) | none |
| Buffer-full covers | yes (#17) | none |

### 18c. TA FIFO map – how many FIFOs each TA has, their depth, what they hold, which are dead

#### How a TA works (`cms/cms_ta.sv`)

- **What it accepts** (lines 83–84): an hring message with `next_hop == LEFT_TA / RIGHT_TA` and `ta_col == MY_COLUMN` (`ta_row` is deliberately not checked). It never back-pressures (`ready = valid && match`), so its occupancy is limited only by credits.
- **FIFOs** (lines 151–176): one `ta_fifo_per_diff_dst` per row/hop in `ROW_START_ID..ROW_END_ID` except `MY_ROW_INT`, selected by **`dst_row`**. The head is re-injected on the vring UP or DN (D1/D3: `rowid` vs `MY_ROW_INT`; D2: shortest path `dir_is_asc_d2`).
- **Why per row:** the TA turns hring traffic onto the vring, so the only decision left is which row/hop to deliver to; credits are also kept per destination row (`TGR2TA_credit_counter[rowid]` in D1/D3, `CSB2TA_credit_counter[rowid]` in D2).

| TA | Row range (`ROW_END_ID`) | FIFOs built | Count |
|---|---|---|---|
| D1 col0 / col1, D3 col5 / col6 (row 1) | 0..3 (`NUM_ROWS-1`) | FIFO[0], [2], [3] | 3 |
| D2 hops 0 / 7 / 3 / 4 | 0..7 (`NUM_FULL_RING-1`) | every hop except its own | 7 |

#### TA depth and why

`TA_BUFFER_DEPTH = MAX_TA_CREDITS_PER_TGR = 4` for every TA (`mesh/sva/mesh_top.sv:620, 1036, 1842`; D3-side D2 also uses it).

- Each TA sits on a 3-node hring (TGR, ASF, TA). The only TGR that sends to it is the **one TGR across the ASF**; the node's own TGR never sends to its own TA (the TGR only uses `RIGHT_TA / LEFT_TA` for `ta_col != MY_COLUMN`).
- That TGR holds `MAX_TA_CREDITS_PER_TGR = 4` credits per TA column (`TA2TGR_credit_counter[colid]`, `cms/cms_tgr.sv`). The credit is per **TA**, not per destination row, so all 4 messages can carry the same `dst_row` and land in one FIFO. Each FIFO therefore needs 4.
- The same 4 credits also cap the **whole TA** at 4 messages (`num_msg_in_ta`). A D2 TA has 7 × 4 = 28 entries but can never hold more than 4.

#### What each TA holds

| TA | Fed by (TGR across the ASF) | Traffic | Live FIFOs | Dead FIFOs |
|---|---|---|---|---|
| **D1 col0** | D2 hop 7 TGR, FIFO[0] | D2 → D1 col0 with a turn, `dst_row ∈ {0, 2, 3}` (`ASM_d2_out_ta_when_indirect`, `ASM_d2_ta_col_dst_col0`) | [0], [2], [3]; rows 0 / 3 are bufferless CRS, so their credit check is bypassed (`D1_BUFLESS_DST`, `cms/cms_ta.sv`) | none |
| **D1 col1** | D2 hop 0 TGR | none: D2 → col1 never turns (`ASM_d2_ta_row_dst_col1`), col0 → col1 is forbidden (`ASM_d1_dst_not_dummy_col`), D1 / D3 turns always pivot at col 3 (`ASM_d1_ta_col_is_d2`, `ASM_d3_ta_col_is_d2`) | – | **[0], [2], [3]** |
| **D2 hop 7** | D1 col0 TGR, FIFO[3] | D1 col0 → D2 with a turn, `dst_row != 7` (`ASM_d1_col0_ta_dst_row_not_7`) | [0]..[6] | none |
| **D2 hop 0** | D1 col1 TGR, FIFO[3] | D1 col1 → D2 with a turn, `dst_row != 0` (`ASM_d1_col1_ta_dst_row_not_0`) | [1]..[7] | none |
| **D2 hop 3** | D3 col5 TGR, FIFO[3] | D3 col5 → D2 with a turn, `dst_row != 3` (`ASM_d3_col5_ta_dst_row_not_3`) | all except own [3] | none |
| **D2 hop 4** | D3 col6 TGR, FIFO[3] | D3 col6 → D2 with a turn, `dst_row != 4` (`ASM_d3_col6_ta_dst_row_not_4`) | all except own [4] | none |
| **D3 col5** | D2 hop 3 TGR | none: D2 → col5 never turns, D1 cannot target D3 (`ASM_d1_dst_not_d3`), D3 turns pivot at col 3 | – | **[0], [2], [3]** |
| **D3 col6** | D2 hop 4 TGR | none (same reasons) | – | **[0], [2], [3]** |

Turns only happen in two directions: **D2 → D1 col0** (at the D1 col0 TA) and **D1 / D3 → D2** (at the D2 TAs). Nothing ever turns at D1 col1, D3 col5 or D3 col6, which matches the mesh_top comment "D3 TA carries no traffic" (`mesh_top.sv:1838`).

#### Dead TA FIFOs

| TA | Dead FIFOs | Entries |
|---|---|---|
| D1 col1 | [0], [2], [3] (whole TA) | 12 |
| D3 col5 | [0], [2], [3] (whole TA) | 12 |
| D3 col6 | [0], [2], [3] (whole TA) | 12 |
| **Total** | 9 FIFOs | **36** |

**Impact:**
- No functional effect: pure dead state, like the dead TGR FIFOs (18a).
- Any TA cover or check in these three TAs can never fire, so a bounded or unreachable result there has this reason. The TA-full covers (`num_msg_in_ta == TA_BUFFER_DEPTH`, `cms/cms_ta.sv:647–667`) are reachable in the D1 col0 and D2 TAs, where one TGR's 4 credits can fill the TA.

#### TGR vs CSB vs TA

| | TGR | CSB | TA |
|---|---|---|---|
| Input | vring | vring | hring |
| Output | hring | local agents | vring |
| FIFO chosen by | exit column | `src_agt` | `dst_row` |
| FIFOs | 4 | 2 | 3 (D1 / D3), 7 (D2) |
| Depth | 8 / 2 / 21 | 10 / 24 | 4 |
| Dead | 8 per-column (18a) | none | whole TA at D1 col1, D3 col5, D3 col6 (9 FIFOs) |

### 18d. Egress FIFO map – how many FIFOs each egress has, their depth, what they hold, which are dead

#### How an egress works (`cms/cms_egress.sv`, `cms/crs_egress.sv`)

- **Input:** messages injected by the two local agents (agt0, agt1).
- **Routing row** (`cms/cms_egress.sv:161–202`, `cms/crs_egress.sv:168–176`): `ta_valid ? ta_row : dst_row`.
  - routing row != my row → `egress_fifo_per_diff_dst[row]` (SCMS) / `crs_egress_fifo_per_dst[row]` (CRS); drained onto the vring UP or DN (D1/D3: `rowid` vs `MY_ROW_INT`; D2: `dir_is_asc_d2`) towards that row's TGR / CSB.
  - routing row == my row → a **colloc FIFO** (`next_hop = COLLOC_TGR`), drained straight into the node's own TGR (SCMS) or CSB (CRS):
    - `egress_fifo_per_colloc_up_dst`: written **only by agt0**;
    - `egress_fifo_per_colloc_dn_dst`: written **only by agt1**.
- **Credits:** each per-row FIFO needs a credit for its destination row (`MAX_TGR_CREDITS_PER_EGRESS = 2` for SCMS, `MAX_CSB_CREDITS_PER_EGRESS = 2` for CRS). Each colloc FIFO has `2 >> 1 = 1` credit (up for agt0, dn for agt1). This per-agent split is why a TGR colloc FIFO or a CSB FIFO only ever gets 1 own credit (18a, 18b).
- **Bufferless rows:** in D1/D3, credits towards rows 0 / 3 are frozen and bypassed (`cms/cms_egress.sv:262–266`; CRS side forces the colloc credit to 1 via `IS_BUFFER_LESS_CRS`) because `crs_bufferless` never returns credits.

| Egress | Row range (`ROW_END_ID`) | Per-row FIFOs | Colloc FIFOs | Total |
|---|---|---|---|---|
| SCMS D1 / D3 (row 1) | 0..3 (`NUM_ROWS-1`) | [0], [2], [3] | up (agt0), dn (agt1) | 5 |
| CRS D1 col0 rows 0 / 2 / 3 | 0..3 (`NUM_CRS+1`) | the 3 rows other than its own | up, dn | 5 |
| SCMS D2 hops 0 / 3 / 4 / 7 | 0..7 (`NUM_FULL_RING-1`) | the other 7 hops | up, dn | 9 |
| SCRS D2 hops 1 / 2 / 5 / 6 | 0..7 (`NUM_FULL_RING-1`) | the other 7 hops | up, dn | 9 |

#### Egress depth and why

`EGRESS_BUFFER_DEPTH = CMS_EGR_BUFFER_DEPTH = 2` (SCMS) and `CRS_EGRESS_BUFFER_DEPTH = CRS_EGR_BUFFER_DEPTH = 2` (CRS), `mesh/sva/mesh_top.sv` parameters.

- The egress is the **only back-pressured block**; its depth is **not** derived from credits like TGR / CSB / TA.
- `num_msg_in_egress` counts the whole egress. `ASM_ready_0_if_egress_full`, `ASM_one_ready_0_if_egress_almost_full`, `ASM_ready_1_if_egress_not_full` (`cms/cms_egress.sv:69–82`, same in `crs_egress.sv`) stall the agents: at depth no agent is ready, at depth − 1 only one, otherwise both.
- So the **whole egress** holds at most 2 messages. Each FIFO is also 2 deep because both can go to the same row (e.g. both agents in the same cycle), so no egress FIFO can overflow.
- The value 2 is a modelling choice to keep state small; messages wait in the egress for downstream credits rather than being dropped.

#### What each egress holds (`cms/egress_d1_to_d2_cns.sv`)

| Egress | Allowed destinations | Live per-row FIFOs | Colloc carries | Dead |
|---|---|---|---|---|
| **D1 col0 SCMS (row 1)** | `dst_col ∈ {0, 3}`; col0 → `dst_row` 0..3 (`ASM_d1_col0_dst_row_le_3`); D2 → row 1 with or without a turn (`ASM_d1_to_d2_wo_ta_dst_row_1`, `ASM_d1_ta_row_dst_d2`) | [0], [2], [3]: col0 vring traffic (rows 0 / 3 credit-bypassed) | own row-1 agents and all D1 → D2 traffic (pivot at row 1) | none |
| **D1 col1 SCMS** | col1 only at `dst_row == 1` (`ASM_d1_dst_row_col1`); D2 → row 1 | – | everything | **[0], [2], [3]** |
| **D3 col5 / col6 SCMS** | D3 only to itself, same row (`ASM_d3_no_ta_intra`); D2 → row 1 (`ASM_d3_no_ta_dst_row1`, `ASM_d3_ta_row_dst_d2`) | – | everything | **[0], [2], [3]** each |
| **D1 col0 CRS (rows 0 / 2 / 3)** | `dst_col ∈ {0, 3}` (`ASM_d1_dst_not_dummy_col`, `ASM_d1_dst_not_d3`); col0 → any row 0..3; D2 → row 1 | all 3: the other col0 rows, incl. row 1 for traffic to D2 or to the row-1 SCMS | own row (own CSB; rows 0 / 3 bufferless) | none |
| **D2 SCMS (hops 0 / 3 / 4 / 7)** | `dst_col = 3` to any hop 0..7; exits col0 → 7, col1 → 0, col5 → 3, col6 → 4 (`ASM_d2_to_d1_wo_ta_*`, `ASM_d2_ta_row_dst_col0`) | all 7 (every hop is reachable as a D2 destination) | own hop | none |
| **D2 SCRS (hops 1 / 2 / 5 / 6)** | same as D2 SCMS (D2 block also binds CRS) | all 7 | own hop (own CSB) | none |

#### Dead egress FIFOs

| Egress | Dead FIFOs | Entries |
|---|---|---|
| D1 col1 SCMS | [0], [2], [3] | 6 |
| D3 col5 SCMS | [0], [2], [3] | 6 |
| D3 col6 SCMS | [0], [2], [3] | 6 |
| **Total** | 9 FIFOs | **18** |

**Impact:**
- Already known: their slot checks are disabled by `ENABLE_SLOT_CHECKS (IS_CMS_IN_D2 || (IS_CMS_IN_D1 && MY_COLUMN == 0))` (`cms/cms_egress.sv:214`), the "18 vacuous covers removed" item in the table below. The FIFOs themselves are still built, so their state remains.
- The same three nodes (D1 col1, D3 col5, D3 col6) also have idle TAs (18c); their TGR carries only own traffic (18a).

#### All four blocks

| | Egress | TGR | CSB | TA |
|---|---|---|---|---|
| Input | agents | vring | vring | hring |
| Output | vring / own TGR or CSB | hring | agents | vring |
| FIFO chosen by | routing row (`ta_row` / `dst_row`); colloc by agent | exit column | `src_agt` | `dst_row` |
| FIFOs | 5 (D1 / D3), 9 (D2) | 4 | 2 | 3 / 7 |
| Depth | 2 | 8 / 2 / 21 | 10 / 24 | 4 |
| Depth set by | back-pressure assumptions | credit pool | credit pool | credit pool |
| Dead | per-row FIFOs at D1 col1, D3 col5, D3 col6 (9) | 8 per-column | none | whole TA at D1 col1, D3 col5, D3 col6 (9) |

### 18e. Depth table – every FIFO, per domain: current, calculated, expected

- **Current** = depth before 18f.
- **Calculated** = the most messages that can actually be in that FIFO at once (credit pool for TGR / TA / CSB; back-pressure cap for the egress); 0 = dead FIFO.
- **Expected** = the depth the FIFO should have (= calculated, except where noted). Values that change in 18f are in **bold**.
- Parameters: `NUM_ROWS = 4`, `NUM_CRS = 2`, `NUM_ROWS_IN_D2 = 2`, `NUM_FULL_RING = 8`, `MAX_TGR_CREDITS_PER_EGRESS = 2`, `MAX_CSB_CREDITS_PER_EGRESS = 2`, `MAX_CSB_CREDITS_PER_TA = 2`, `MAX_TA_CREDITS_PER_TGR = 4`, `CMS_EGR_BUFFER_DEPTH = CRS_EGR_BUFFER_DEPTH = 2`.

#### Domain 1

| Block | Node | FIFO | Current | Calculated | Expected | How calculated |
|---|---|---|---|---|---|---|
| Egress | SCMS col0 row1 | per-row [0], [2], [3] | 2 | 2 | 2 | egress total capped at 2 by `ASM_ready_*` |
| Egress | SCMS col0 row1 | colloc up / dn | 2 | 2 | 2 | same |
| Egress | SCMS col1 row1 | per-row [0], [2], [3] | 2 | 0 (dead) | 2 | never written (18d); kept |
| Egress | SCMS col1 row1 | colloc up / dn | 2 | 2 | 2 | all traffic is colloc |
| Egress | CRS col0 rows 0 / 2 / 3 | per-row (3) / colloc up, dn | 2 | 2 | 2 | egress cap |
| TGR | col0 row1 | colloc-L / colloc-R | 8 | 7 | **7** | rows 0/2/3 CRS egress × 2 + own egress 1 (one agent side) |
| TGR | col0 row1 | FIFO[3] | 8 | 8 | 8 | rows 0/2/3 × 2 + own up 1 + dn 1 |
| TGR | col0 row1 | FIFO[1] | 8 | 0 (dead) | 8 | per-column depth; dead (18a) |
| TGR | col1 row1 | colloc-L / colloc-R | 2 | 1 | 2 | own egress, one agent side; kept at 2 (no depth-1 `dual_wr_fifo`, no covers here) |
| TGR | col1 row1 | FIFO[3] | 2 | 2 | 2 | own up 1 + dn 1 |
| TGR | col1 row1 | FIFO[0] | 2 | 0 (dead) | 2 | dead (18a) |
| TA | col0 row1 | FIFO[0], [2], [3] | 4 | 4 | 4 | one feeding TGR (D2 hop 7) × `MAX_TA_CREDITS_PER_TGR`, credits not per row |
| TA | col1 row1 | FIFO[0], [2], [3] | 4 | 0 (dead) | 4 | whole TA idle (18c) |
| CSB | col0 row2 | left / right | 10 | 9 | 10 | 3 egress × 2 + TA 2 + own 1 per agent side (10 if own credits are not per agent; not re-checked); kept |
| CSB | col0 rows 0 / 3 | – | – | – | – | `crs_bufferless`, no CSB |

#### Domain 2

| Block | Node | FIFO | Current | Calculated | Expected | How calculated |
|---|---|---|---|---|---|---|
| Egress | SCMS hops 0/3/4/7, SCRS hops 1/2/5/6 | per-row (7) / colloc up, dn | 2 | 2 | 2 | egress cap |
| TGR | SCMS hops 0/7/3/4 | colloc-L / colloc-R | 21 | 21 | 21 | 3 other SCMS × (egress 2 + TA 2) + 4 SCRS × 2 + own 1 |
| TGR | SCMS hops 0/7/3/4 | live per-column (hop 0 FIFO[1], hop 7 FIFO[0], hop 3 FIFO[5], hop 4 FIFO[6]) | 21 | 16 | **16** | 3 other SCMS × 2 + 4 SCRS × 2 + own up 1 + dn 1; turned TA traffic is always colloc |
| TGR | SCMS hops 0/7/3/4 | dead per-column (hop 0 FIFO[0], hop 7 FIFO[1], hop 3 FIFO[6], hop 4 FIFO[5]) | 21 | 0 (dead) | **16** | per-column depth; dead (18a) |
| TA | SCMS hops 0/7/3/4 | 7 per-hop FIFOs | 4 | 4 | 4 | one feeding TGR (D1/D3 across the ASF) × 4 |
| CSB | SCRS hops 1/2/5/6 | left / right | 24 | 23 | 24 | 4 SCMS × (2 + 2) + 3 other SCRS × 2 + own 1 per agent side (24 if not per agent); kept |

#### Domain 3

| Block | Node | FIFO | Current | Calculated | Expected | How calculated |
|---|---|---|---|---|---|---|
| Egress | SCMS col5 / col6 row1 | per-row [0], [2], [3] | 2 | 0 (dead) | 2 | never written (18d); kept |
| Egress | SCMS col5 / col6 row1 | colloc up / dn | 2 | 2 | 2 | all traffic is colloc |
| TGR | col5 / col6 row1 | colloc-L / colloc-R | 2 | 1 | 2 | own egress, one agent side; kept at 2 |
| TGR | col5 / col6 row1 | FIFO[3] | 2 | 2 | 2 | own up 1 + dn 1 |
| TGR | col5 FIFO[6] / col6 FIFO[5] | per-column | 2 | 0 (dead) | 2 | dead (18a) |
| TA | col5 / col6 row1 | FIFO[0], [2], [3] | 4 | 0 (dead) | 4 | whole TA idle (18c) |
| CSB | – | – | – | – | – | no CRS in D3 |

**Result:** the only real mismatch is the TGR, where one `TGR_BUFFER_DEPTH` serves two FIFO kinds with different credit pools (D1 col0: colloc 7 vs per-column 8; D2: colloc 21 vs per-column 16). Everything else either matches, is dead state, or has 1 spare entry (CSB, left as is). Fixed in 18f.

### 18f. Change – separate TGR colloc depth (`TGR_COLLOC_BUFFER_DEPTH`)

**Why:** all four TGR FIFOs shared `TGR_BUFFER_DEPTH`, set to the larger of the two needs (#16). The FIFO kind with the smaller credit pool could therefore never fill, which made 10 of the 11 never-hit covers in #17 unreachable by construction.

**What changed**

| File | Line | Before | After | Why |
|---|---|---|---|---|
| `cms/cms_tgr.sv` | 13 | – | `parameter TGR_COLLOC_BUFFER_DEPTH = TGR_BUFFER_DEPTH` | new depth for the colloc FIFOs; default keeps old behaviour |
| `cms/cms_tgr.sv` | 246, 261 | `.DEPTH (TGR_BUFFER_DEPTH)` | `.DEPTH (TGR_COLLOC_BUFFER_DEPTH)` | `tgr_fifo_per_colloc_right_dst` / `_left_dst`; `tgr_fifo_per_diff_dst` keeps `TGR_BUFFER_DEPTH` |
| `cms/cms_top.sv` | 14 | – | `parameter TGR_COLLOC_BUFFER_DEPTH = TGR_BUFFER_DEPTH` | pass-through; `mesh_top_DMR.sv` and other users are unaffected by the default |
| `cms/cms_top.sv` | 382 | – | `.TGR_COLLOC_BUFFER_DEPTH (TGR_COLLOC_BUFFER_DEPTH)` | connect to `cms_tgr` |
| `mesh/sva/mesh_top.sv` | 621 (D1) | – | col0: `(NUM_ROWS-1)*MAX_CSB_CREDITS_PER_EGRESS + (MAX_TGR_CREDITS_PER_EGRESS>>1)` = 7; col1: `MAX_TGR_CREDITS_PER_EGRESS` = 2 | colloc pool (18e) |
| `mesh/sva/mesh_top.sv` | 1038 / 2032 (D2, D1-side / D3-side) | `TGR_BUFFER_DEPTH` = 21 (colloc formula) | `TGR_BUFFER_DEPTH = (NUM_FULL_RING-NUM_ROWS_IN_D2*NUM_CRS-1)*MAX_TGR_CREDITS_PER_EGRESS + NUM_ROWS_IN_D2*NUM_CRS*MAX_CSB_CREDITS_PER_EGRESS + MAX_TGR_CREDITS_PER_EGRESS` = 16 | per-column pool: no TA credits (18e) |
| `mesh/sva/mesh_top.sv` | 1039 / 2033 (D2) | – | `TGR_COLLOC_BUFFER_DEPTH` = the old 21 formula | colloc pool unchanged |
| `mesh/sva/mesh_top.sv` | 1846 (D3) | – | `TGR_COLLOC_BUFFER_DEPTH (MAX_TGR_CREDITS_PER_EGRESS)` = 2 | unchanged value, explicit |

**New TGR depths**

| TGR | Colloc (before → after) | Per-column (before → after) |
|---|---|---|
| D1 col0 | 8 → **7** | 8 → 8 |
| D1 col1, D3 col5 / col6 | 2 → 2 | 2 → 2 |
| D2 hops 0/7/3/4 | 21 → 21 | 21 → **16** |

**Expected effect on the 19 bounded covers (#17)**

| Covers | Before | After |
|---|---|---|
| D1 col0 colloc R / L (2) | never (7 < 8) | ~~reachable, shallow~~ **still never** – corrected in #19: the FIFO drains while it fills, peak 6 < 7 |
| D1 col0 left non-colloc (1) | never (8 + 1 > 8) | **still never**: left output at col0 is colloc-left only, so FIFO[3] full (8) + 1 colloc message = 9 > pool 8. Not fixable by depth (FIFO[3] needs 8). Remove or waive |
| D2 non-colloc, full FIFO's own head leaving (4: hops 3/4 right, hops 0/7 left) | never (16 < 21) | **reachable, deep**: all 16 egress credits for this hop in one exit column |
| D2 non-colloc, other side (4: hops 0/7 right, hops 3/4 left) | never | **reachable, very deep**: 16 per-column + 1 colloc message, which must be turned D1/D3 traffic via a D2 TA (pool 16 + 6 TA = 22) |
| D2 colloc R / L (8) | reachable, deep | unchanged (depth still 21) |

So 10 of the 11 never-hit covers become reachable. The 2 D1 col0 colloc covers are the only shallow ones; the 8 D2 non-colloc covers need 16–17 messages, comparable to the D2 colloc covers that are already bounded at 21–27, so they may still end bounded unless given more depth / time.

**State:** D1 col0 colloc FIFOs −2 entries; each D2 TGR's two per-column FIFOs (live and dead) −10 entries, i.e. −40 over the four D2 TGRs.

**Verification:** `slang --single-unit` on `mesh_top` (library dirs from `mesh_top.f`) shows no diagnostic for `TGR_COLLOC_BUFFER_DEPTH`, `cms_tgr` or any parameter override. The remaining errors are the pre-existing ones of the full standalone build (undeclared `FULL_MSG__st` etc. in `cms_top` from file order, `-Windex-oob` in unused generate branches of `mesh_top`).

**Re-run:** all TGR buffer-full covers (D1 col0, D2), all TGR / TA / egress slot checks, TGR `fwd_prog`, and the #15 egress colloc-DN slot check (D1 col0 colloc FIFO is now exactly its credit pool).

**Follow-up:** remove D1 col0 `COV_left_valid_out_after_noncolloc_buffer_full`, which stays unreachable – done in 18g.

### 18g. Change – D1 col0 left non-colloc cover restricted to D2

**Why:** `COV_left_valid_out_after_noncolloc_buffer_full` = `(|fifo_full) && left_valid_out && left_ready_in`. At the D1 col0 TGR:
- `MY_COLUMN = 0 = COL_START_ID`, so the left arbiter range `[MY_COLUMN:COL_START_ID]` is `[0:0]`: the **left output can only come from colloc-left**;
- the only live per-column FIFO is FIFO[3] (FIFO[1] is dead, 18a), depth 8;
- so the cover needs FIFO[3] full (8 messages) **and** a colloc-left message leaving at the same time = 9 messages;
- the whole TGR credit pool is 8 (rows 0/2/3 CRS egress × 2 + own up 1 + dn 1), and FIFO[3] and colloc share it (the same egress credit towards row 1 is used for both);
- 9 > 8, so the cover is unreachable for every depth choice. FIFO[3] cannot be made shallower than 8 without overflowing.

**Change**

| File | Line | Before | After |
|---|---|---|---|
| `cms/cms_tgr.sv` | 800–806 | cover generated in every TGR of `gen_buf_full_cov` (D1 col0 + D2) | wrapped in `if (IS_CMS_IN_D2) begin : gen_left_noncolloc_cov` |

The other three buffer-full covers are unchanged. In D2 the cover is reachable (18f), so it is kept there.

**Impact**
- D1 col0 `COV_left_valid_out_after_noncolloc_buffer_full` is no longer generated: one fewer bounded cover.
- **Hierarchy name change in D2:** the cover is now `...cms_tgr_inst.gen_buf_full_cov.gen_left_noncolloc_cov.COV_left_valid_out_after_noncolloc_buffer_full`. Update any waiver / tcl / report filter that uses the old path (none found in the repo).
- The 19 bounded covers from #17 now map to: 2 expected to hit (D1 col0 colloc), 8 D2 non-colloc reachable but deep, 8 D2 colloc reachable but deep, 1 removed.

**Verification:** `slang --single-unit` on `mesh_top` shows no diagnostic in `cms_tgr.sv`; the error/warning counts are the same as in 18f (pre-existing standalone-build errors only).

**Re-run:** all TGR buffer-full covers.

---

## 19. D1 col0 TGR colloc-full covers still not hit with depth 7

**Covers (bounded after the 18f run)**

| Cover | Bound | Time (s) |
|---|---|---|
| `mesh_top.D1_SCMS_COL[0].D1_SCMS_ROW[1].D1_SCMS_ROW_1.scms_d1_inst.cms_tgr_inst.gen_buf_full_cov.COV_right_valid_out_after_colloc_buffer_full` | 21 | 13836.5 |
| `mesh_top.D1_SCMS_COL[0].D1_SCMS_ROW[1].D1_SCMS_ROW_1.scms_d1_inst.cms_tgr_inst.gen_buf_full_cov.COV_left_valid_out_after_colloc_buffer_full` | 26 | 44560.0 |

**Reason (bucket view):** the colloc FIFO is a 7-slot bucket with 2 inlet pipes (`up`, `dn`) and 1 drain. It is full only if all 7 credited messages are inside at once. 18f counted credits only and missed that the bucket drains while it fills.

1. **The drain never stops.** Output stalls only if `right_ready_in` / `left_ready_in` = 0. These come from the hring `ready_out = ~slot_data_valid | (slot_data_valid & sink_valid)` (`mesh/sva/mesh_ring.sv` L299). Col0's right-out slot is fed only by col0's left slot (wrap), and everything there is sunk at col0 (agt0 drop / TA, both always ready). Colloc output (`COLLOC_DSTBRIDGE`) never goes on the hring. So ready is always 1 and the colloc FIFO pops 1 message per cycle once it holds ≥ 2 (no credit needed).
2. **Arrivals are limited.** The TGR has only 2 write ports (`tgr_up_valid_in`, `tgr_dn_valid_in`, `cms/cms_top.sv` L536 / L681), shared by vring and own egress → ≤ 2 writes/cycle. For colloc-right (`src_agt=1`): one port brings row 0 (2), the other rows 2/3 (4); own agt1 (1) uses either. So only ~3 cycles can have 2 writes. Colloc-left (`src_agt=0`) has the same shape.
3. **Best case, cycle by cycle:**

| Cycle | In | Out | Count |
|---|---|---|---|
| 1 | 2 | 0 | 2 |
| 2 | 2 | 0 | 4 |
| 3 | 2 | 1 (first pop: req → gnt → `valid_out` → `rd_en`) | 5 |
| 4 | 1 | 1 | 5 |

   The drain can lose at most one more cycle, when FIFO[3] wins the right round-robin once (FIFO[3] can hold only the own agt0 credit, 1 message, because the row credits are all in the colloc FIFO) → **peak 6 < 7**.

   **Colloc-left is even lower: peak 5 < 7.**
   - `tgr_left_ready_in = hring_left_ready_in` (`cms/cms_top.sv` L765). Col0's left slot only carries messages arriving for col0, which are always sunk (agt0 drop / TA), so it is always ready.
   - The left arbiter at col0 has a single client, `[MY_COLUMN:COL_START_ID] = [0:0]`. With no FIFO[3]-style competitor, the drain never skips a cycle and the "+1" above does not apply.
   - The agt0 drop arbiter (`cms_top.sv` L792–793) gives the ring priority but does not stall the TGR (the TGR message pops anyway), so it cannot help fill the FIFO.
4. A deeper bound does not help: the limit is the arrival rate, not the number of cycles.

**Conclusion:** both covers are unreachable at D1 col0. Depth 7 is still correct for overflow safety (7 credits can be outstanding); not filling is a timing property, so the depth is not lowered to 6.

**Options (not applied)**
- Restrict both covers at D1 col0 (same pattern as 18g, e.g. `if (IS_CMS_IN_D2)`), or waive them in Jasper.
- Optional helper cover `colloc count >= 6` to confirm the peak, and assertion `colloc count <= 6` to prove the bound.

---

## 20. InjAS – separate ring and coloc starvation counters (HAS alignment)

**FSDB:** none (spec review).

**What happened:** after #10, one counter served both requesters and reset only when nothing was starved. Example: T coloc starved (`colloc_tgr_req && !colloc_tgr_gnt`) → counter 1; T+1 coloc injects but ring starved (`valid_out && !ready_in`) → counter 2. Neither path was starved 2 cycles, yet the threshold was approached. The counter also held on idle, so non-consecutive starved cycles added up.

**Root cause:** the HAS (Half Ring Inject Anti-starvation) specifies **4 TX counters, 2 per direction: one for ring transactions, one for coloc** (RX: 1 per direction). Egress and TA share the ring counter (the inter-queue arb picks the competing queue). The model merged ring and coloc into one counter.

**Fix:** two counters, one shared token FSM.

| File | Line | Change | Why |
|---|---|---|---|
| `common/injection_anti_starvation.sv` | 37-75 | `injas_counter` → `ring_cnt` + `colloc_cnt`; each increments only on its own starvation, clears only on its own injection, holds when its path is idle. `injas_need = (ring_at_th && !ring_progress) \|\| (colloc_at_th && !colloc_progress)` | HAS: separate ring / coloc counters; progress on one path cannot hide starvation on the other (keeps #10) |
| `common/injection_anti_starvation.sv` | 110, 119 | `injas_reserve_req_out` / `token_grabbed_comb` = `injas_need && injas_token` | One token grab when either counter is at threshold |
| `common/injection_anti_starvation.sv` | 199-250 | New asserts: counter inc / clear / hold per path, saturation, `AST_alt_starve_no_accumulate` (the T / T+1 case), grab only at threshold, starved path at threshold must grab, grab → `reserve_req_out` | Check the counter rules on every InjAS instance |
| `cms/cms_top.sv` | 717-773 | `gen_injas_chk` (D1 col0 + D2, msg up/dn InjAS): covers for alternating starvation, both at threshold, grab by both / coloc only / ring only, one bubble serving both paths, ring served while coloc still starved with token held; liveness `AST_injas_ring/colloc_starve_resolved` (counter at threshold eventually clears) | Witness the corner cases and check the mechanism serves both paths |

**Not changed:** token release stays `flag_token_grabbed && injas_reserve_ack_in`, so the token is held until the ack even if both paths inject earlier. Credit / hring / RX-style instances (coloc tied 0) behave exactly as before (`colloc_cnt` stays 0).

**Open (confirm with RTL):** HAS says "reaches above threshold" (model: `== INJAS_THRESHOLD`); whether a counter clears or holds when its requester stops requesting.

**Verification:** `slang` on `injection_anti_starvation` (default and `INJAS_THRESHOLD=2`): clean. `cms_top` standalone: no diagnostics in the new block; remaining errors are pre-existing (use-before-declare at L819+, `` `NUM_D2_FULL_RING`` macro order).

**Impact:** the threshold is reached later than before in mixed ring/coloc starvation, so the token is grabbed later (it was too optimistic before). Re-run the `u_injas_chk` checkers, the D1 col0 / D2 egress and TA `fwd_prog`, and the new `gen_injas_chk` covers/asserts. Expected: all `COV_injas_*` covered, all asserts proven (the liveness ones may be expensive).

### 20 – D2 / D3 regression: unreachable InjAS preconditions (after 20a)

**Source:** `mesh/scripts/jgproject_…_1226112261122611226112261/jg.log`. 84 `AST_*:precondition1` covers proven **unreachable** (engines `PRE` / `Mpcustom3`, bound `Infinite`) on 20 D2 / D3 InjAS instances. No assert failed. An unreachable precondition means the assert can never fire on that instance (vacuous), so it proves nothing there.

**Verdict: all 84 are legal.** Each is a ring direction or credit ring where, by topology or traffic, the path never injects, never starves, or never starves long enough to grab the token. None points to a model bug. They are guarded off per instance (no waivers needed).

**Topology used below.** Every D12 / D32 hring is a 3-node folded `mesh_ring`: `[D1 SCMS] – ASF – [D1-side D2 SCMS, hops 0/7]` and `[D3-side D2 SCMS, hops 3/4] – ASF – [D3 SCMS col5/col6]` (`mesh/sva/mesh_top.sv` `D12_HRING` / `D32_HRING`). Each SCMS is an **end node**: on the side away from the ASF its output goes straight into its own U-turn, so it has no destination in that direction. The credit hring has the same node positions; its InjAS `valid_out` is `TA2TGR_credit_return_left/right.valid` (the TA returning credits).

| # | Instance (`mesh_top.…`) | InjAS | Unreachable preconditions | Reason | Legal? |
|---|---|---|---|---|---|
| 1 | `D1_SIDE_D2_SCMS_COL[2].ROW[0/1]` (hops 0/7) | `right_dirn` | ring inc, ring clr, grab_only, grab_sends, ring_starved_grabs | Right end of the D12 hring: nothing to the right, `hring_right_valid_out` never 1 (mirror of D1 col0 `left_dirn`, 20a) | yes |
| 2 | `D3_SIDE_D2_SCMS_COL[0].ROW[0/1]` (hops 3/4) | `left_dirn` | same 5 | Left end of the D32 hring: never injects left | yes |
| 3 | `D3_SCMS_COL[1/2].ROW[1]` (col5/col6) | `right_dirn` | same 5 | Right end of the D32 hring: never injects right | yes |
| 4 | D1-side D2 hops 0/7 | `credit_right_dirn` | same 5 | TA at a right end never returns credits rightwards: `valid_out` never 1 | yes |
| 5 | D3-side D2 hops 3/4 | `credit_left_dirn` | same 5 | TA at a left end never returns credits leftwards | yes |
| 6 | D3 col6 | `credit_right_dirn` | same 5 | Same as #4 (right end) | yes |
| 7 | D1-side D2 hops 0/7 | `credit_left_dirn` | ring inc + 3 grab | Returns credits left, but it is the first node in that direction: the incoming slot is always empty, so it never starves | yes |
| 8 | D3-side D2 hops 3/4 | `credit_right_dirn` | ring inc + 3 grab | Same as #7, mirrored | yes |
| 9 | D3 col6 | `credit_left_dirn` | ring inc + 3 grab | Same as #7 | yes |
| 10 | D3 col5 | `credit_right_dirn` | ring inc + 3 grab | Same as #7 (injects via its U-turn, slot never occupied) | yes |
| 11 | D3 col5 | `credit_left_dirn` | grab_only, grab_sends, ring_starved_grabs | Does starve (inc reachable), but the starvation always ends before `INJAS_THRESHOLD` cycles, so the token is never grabbed | yes |
| 12 | `D3_SIDE_D2_SCMS_COL[0].ROW[1]` (hop 4) | `credit_dn_dirn` (D2 full credit ring) | grab_only | Starves, but never at threshold when the token passes; no grab. `grab_sends` has the same antecedent (`token_grabbed_comb`), so it is unreachable too (not yet reported) | yes |
| 13 | `D2_ECRS_COLUMNS[1].ROWS[0]` (SCRS hop 5) | `credit_up_dirn` (D2 full credit ring) | grab_only | Same as #12 | yes |

Consistent with this: the full-ring PID checker on the same D2 credit rings reports `PID_1_req_out_pulse` / `PID_11_req_out_lockout_token` preconditions unreachable at hops 4 / 5 (no grab ⇒ no `reserve_req_out`). The 17 unreachable `PID_*` preconditions (mainly `PID_16_ack_out_lockout_token_req`, `PID_1_ack_out_pulse` on D2 credit rings) belong to the RTL checker `full_ring_reserve_ack_intf_chk` and are **not** changed here.

**Fix (guards, same parameters as 20a).** New selectors in `cms/cms_top.sv` (before the msg-up InjAS): `INJAS_D1_C0`, `INJAS_D2_D1SIDE = IS_CMS_IN_D2 && IS_TOP_CMS`, `INJAS_D2_D3SIDE = IS_CMS_IN_D2 && !IS_TOP_CMS`, `INJAS_D3_C5`, `INJAS_D3_C6` (`MY_COLUMN == NUM_COLS_D1+NUM_COLS_D2+2/3`).

| File | InjAS | RING | RING_STARVE | GRAB | Covers rows |
|---|---|---|---|---|---|
| `cms/cms_top.sv` | `left_dirn` | `!(D1_C0 \|\| D2_D3SIDE)` | same | same | 2 (+ D1 col0 from 20a) |
| `cms/cms_top.sv` | `right_dirn` | `!(D2_D1SIDE \|\| D3)` | same | same | 1, 3 |
| `cms/cms_top.sv` | `credit_left_dirn` | `!(D1_C0 \|\| D2_D3SIDE)` | `D3_C5` only | `0` everywhere | 5, 7, 9, 11 (+ D1 from 20a) |
| `cms/cms_top.sv` | `credit_right_dirn` | `!(D2_D1SIDE \|\| D3_C6)` | D1 col1 only | `0` everywhere | 4, 6, 8, 10 (+ D1 from 20a) |
| `cms/cms_top.sv` | `credit_dn_dirn` | 1 | `!D1_C0` | `!D1_C0 && !(D2_D3SIDE && MY_CRS_ID==4)` | 12 |
| `cms/crs_top.sv` | `credit_up_dirn` | 1 | `IS_CRS_IN_D2` | `IS_CRS_IN_D2 && MY_CRS_ID != 5` | 13 |

GRAB is now 0 on every hring credit InjAS: no D1 / D2 / D3 hring credit ring ever grabs the token. RING_STARVE on the hring credit rings stays only where it was proven reachable (D1 col1 right, D3 col5 left).

**Caveat:** rows 11–13 depend on traffic (starvation shorter than `INJAS_THRESHOLD`), not on topology. If `INJAS_THRESHOLD`, credit counts or routing change, re-check them; the guard would then hide a real grab.

**Verification:** `slang --parse-only` on `cms/cms_top.sv`: clean (`crs_top.sv` only shows the pre-existing `` `NUM_D2_FULL_RING`` macro error when parsed standalone).

**Expected after re-run (D2 / D3):** no unreachable `AST_*:precondition1` on InjAS instances; remaining InjAS asserts all have a reachable trigger.

### 20 – Remaining D1 entries (engine `Cache` / `PRE`)

**Source:** the next run reported 5 covers unreachable with engine `Cache` (the result is reused from the previous proof, not re-proven) and `PRE`. The full names, taken from the same `jg.log`, are `D1_SCMS_COL[1]…scms_d1_inst.injection_anti_starvation_left_dirn` × {ring inc, ring clr, grab_only, grab_sends, ring_starved_grabs}. The same log also had 6 more unguarded D1 entries (grab-only), handled here too. They were missed in 20a because the D1 report used there did not yet have them resolved.

| Instance | InjAS | Unreachable | Reason | Legal? |
|---|---|---|---|---|
| `D1_SCMS_COL[1].D1_SCMS_ROW[1]` | `left_dirn` | all 5 | Every D1 column has its own 3-node hring `[D1 col c] – ASF – [D2 hop]` with the ASF on the right, so col1 is a **left end** exactly like col0: never injects left | yes |
| `D1_SCMS_COL[0].D1_SCMS_ROW[1]` | `credit_up_dirn` | 3 grab | Starves (inc reachable), never for `INJAS_THRESHOLD` cycles when the token passes | yes |
| `D1_SCMS_COL[0].D1_SCMS_ROW[2]` (`crs_top`) | `credit_dn_dirn` | 3 grab | Same as above | yes |

**Fix**

| File | InjAS | Change |
|---|---|---|
| `cms/cms_top.sv` | `left_dirn` | RING / RING_STARVE / GRAB = `!(IS_CMS_IN_D1 \|\| INJAS_D2_D3SIDE)` (was `INJAS_D1_C0`) |
| `cms/cms_top.sv` | `credit_up_dirn` | GRAB = `!INJAS_D1_C0` |
| `cms/crs_top.sv` | `credit_dn_dirn` | GRAB = `IS_CRS_IN_D2` |

**Verification:** `slang --parse-only --single-unit common/mesh_defines.sv cms/cms_top.sv cms/crs_top.sv`: 0 errors.

**Note:** if `Cache` results keep coming back after a code change, the project cache may be stale; re-run with a fresh `jgproject` (or clear the proof cache) so the new guards are elaborated.

### 20 – SCMS without a vring (D1 col1, D3 col5 / col6)

**Source:** D3 col6 row1 `injection_anti_starvation_credit_up_dirn` reported the same 5 preconditions unreachable (ring inc, ring clr, grab_only, grab_sends, ring_starved_grabs). In the previous `jg.log`, on all 12 vring InjAS of D1 col1 / D3 col5 / D3 col6 (`msg_up`, `down`, `credit_up`, `credit_dn`) only `AST_ring_cnt_hold_when_ring_idle:precondition1` (`!valid_out`) was ever covered; the other ring/grab preconditions never resolved and make up most of the bounded list.

**Root cause (legal):** these three SCMS have **no vring**.
- `D1_VRING` loops only `colid < NUM_COLS_D1-1` (col0, `mesh/sva/mesh_top.sv:1397`); `D3_VRING` / `mesh_credits_vring_d3_inst` are commented out (`mesh_top.sv:2385-2440`). `mesh_top_properties.sv` assumes `up/dn_valid_in = 0` on these ports (`no_vring_traffic_into_free_scms_d1_col1` / `_d3`).
- Message ring (`msg_up` / `down`): `valid_out = vring_*_valid_out` = TA or egress non-coloc. The egress is pinned to its own row by the routing cns (coloc only) and the TA carries no traffic (18c) → never 1.
- Credit ring (`credit_up` / `credit_dn`): `valid_out = TGR2CMS_credit_return_tgr_*.valid`. The TGR returns vring credits only `if (rowid != MY_ROW_INT)` (`cms/cms_tgr.sv:440`); own-row credits go on `TGR2CMS_credit_colloc_return_*`. With no vring input, the TGR only holds own-row coloc traffic → never 1.
- So `ring_starved` / `ring_progress` are never true, `ring_cnt` never reaches the threshold and the token is never grabbed: 3 nodes × 4 InjAS × 5 asserts = 60 vacuous asserts. BMC cannot hit them; the proof needs the cross-mesh routing / idle-TA invariants, hence slow (only D3 col6 `credit_up` resolved so far).

**Fix (A):** `cms/cms_top.sv` new selector `INJAS_NO_VRING = (IS_CMS_IN_D1 && MY_COLUMN != 0) || IS_CMS_IN_D3`.

| InjAS | RING | RING_STARVE | GRAB |
|---|---|---|---|
| `msg_up_dirn`, `down_dirn` | `!INJAS_NO_VRING` | `!INJAS_NO_VRING` | `!INJAS_NO_VRING` |
| `credit_up_dirn` | `!INJAS_NO_VRING` | `!INJAS_NO_VRING` | `!INJAS_D1_C0 && !INJAS_NO_VRING` |
| `credit_dn_dirn` | `!INJAS_NO_VRING` | `!INJAS_D1_C0 && !INJAS_NO_VRING` | previous expression `&& !INJAS_NO_VRING` |

**Not done (option B, noted only):** the other vring inputs of these nodes are still undriven / free: `vring_*_ready_in`, `TGR2CMS_credit_return_tgr_ready_*`, injas token / req / ack inputs, and incoming vring credit returns (`TGR2CMS_credit_return_up/dn_d12[1][*]`, `_d32[1..2][*]`). Free credit returns can raise the egress **non-coloc** credit counters (`cms/cms_egress.sv:272`), which are unused there (no non-coloc traffic); coloc counters are fed only by the own TGR. Harmless today, unsound if routing ever lets these nodes send non-coloc traffic.

**Caveat:** valid only while the D1 col1 / D3 egress is pinned to its own row, their TAs carry no traffic, and no D1 col1 / D3 vring exists. Remove the guard if any of these changes.

**Verification:** `slang --parse-only --single-unit common/mesh_defines.sv cms/cms_top.sv cms/crs_top.sv`: 0 errors.

### 20 – 51 bounded InjAS preconditions (after the no-vring guard)

**Source:** 51 `AST_*:precondition1` covers bounded at depth 18–41 (neither hit nor proven unreachable). 43 are structurally impossible (groups 1–3, guarded); 8 are reachable but deep (group 4, kept).

**Group 1 – hring end SCMS, ASF-facing side never starves (24).** Every hring is `[SCMS] – ASF – [SCMS]`, folded at each SCMS. The slot an SCMS injects into on its ASF-facing side is fed only by its own U-turn, and everything that reaches the ring end is for that node (dst bridge / TA) and sinks there (log #19). So `ready_in` is always 1.

| Instance | InjAS | Bounded |
|---|---|---|
| D1 col0 row1, D1 col1 row1 | `right_dirn` | inc, grab_only, grab_sends, ring_starved_grabs |
| D1-side D2 hops 0 / 7 | `left_dirn` | same |
| D3-side D2 hops 3 / 4 | `right_dirn` | same |
| D3 col5 / col6 row1 | `left_dirn` | same |

**Group 2 – vring end rows never starve (4).** The D1 col0 vring is folded at row 0 (drops from UP) and row 3 (drops from DN) (`RING_ON_UP`, `mesh_top.sv:810-818`). Row 0's DN slot and row 3's UP slot are fed only by their own U-turn, whose arrivals always sink there.

| Instance | InjAS | Bounded |
|---|---|---|
| D1 row0 bufferless | `down_dirn` | ring inc, ring_starved_grabs |
| D1 row3 bufferless | `msg_up_dirn` | ring inc, ring_starved_grabs |

(`grab_only` / `grab_sends` stay: coloc starvation can still grab.)

**Group 3 – credit hring at an idle TA never injects (7).** The credit hring only carries TA credit returns. D1 col1, D3 col5, D3 col6 have no vring, so their TA never turns traffic and never returns a credit.

| Instance | InjAS | Bounded |
|---|---|---|
| D1 col1 | `credit_left_dirn` / `credit_right_dirn` | clr / inc, clr |
| D3 col5 | `credit_left_dirn` / `credit_right_dirn` | inc, clr / clr |
| D3 col6 | `credit_left_dirn` | clr |

Correction to the earlier D2/D3 entry: RING_STARVE was kept on for D1 col1 `credit_right` and D3 col5 `credit_left` because they were absent from an *unreachable* list; they were simply not resolved yet.

**Fix (applied)**

| File | InjAS | RING | RING_STARVE | GRAB |
|---|---|---|---|---|
| `cms/cms_top.sv` | `left_dirn` | `!(IS_CMS_IN_D1 \|\| INJAS_D2_D3SIDE)` (unchanged) | `0` | `0` |
| `cms/cms_top.sv` | `right_dirn` | `!(INJAS_D2_D1SIDE \|\| IS_CMS_IN_D3)` (unchanged) | `0` | `0` |
| `cms/cms_top.sv` | `credit_left_dirn` | `!(INJAS_D1_C0 \|\| INJAS_D2_D3SIDE \|\| INJAS_NO_VRING)` | `0` | `0` |
| `cms/cms_top.sv` | `credit_right_dirn` | `!(INJAS_D2_D1SIDE \|\| INJAS_NO_VRING)` | `0` | `0` |
| `cms/crs_bufferless.sv` | `msg_up_dirn`, `down_dirn` | unchanged | `(MY_ROW != 0) && (MY_ROW != NUM_ROWS-1)` (= 0 for rows 0/3) | unchanged |

Removed the now-unused `INJAS_D3_C5` / `INJAS_D3_C6` selectors. No hring (msg or credit) InjAS now has ring-starve or grab checks: no hring SCMS can starve.

**Group 4 – reachable but deep (8, kept).** D1 col0 row1 SCMS `down_dirn` and D1 row2 CRS `msg_up_dirn`: grab_only, grab_sends, ring_starved_grabs, colloc_starved_grabs. Ring / coloc starvation alone is covered there; the grab additionally needs 2 back-to-back passing (or dropping) messages from the row above / below plus the token at that hop (~25–35 cycles of `mesh_top`). Engines unchanged.

**Caveat:** groups 1–2 rely on "everything that reaches a ring end sinks there" and group 3 on the D1 col1 / D3 TAs being idle (no vring). Re-enable if the hring/vring topology or routing cns change.

**Verification:** `slang --parse-only --single-unit common/mesh_defines.sv cms/cms_top.sv cms/crs_top.sv cms/crs_bufferless.sv`: 0 errors.

### 20 – Coloc grab unreachable where upstream holds fewer than 3 credits (D1 col0 row1 DN, D1 row2 UP)

**Source:** after the group 1–3 guards, `mesh_top.D1_SCMS_COL[0].D1_SCMS_ROW[1].D1_SCMS_ROW_1.scms_d1_inst.injection_anti_starvation_down_dirn.gen_grab_chk.gen_colloc_grab.AST_colloc_starved_grabs_token:precondition1` was proven **unreachable** (`AMcustom5`, proof depth 28, bound `Infinite`). 7 covers stayed bounded: the group 4 ring grabs (6) and D1 row2 CRS `msg_up_dirn` `AST_colloc_starved_grabs_token:precondition1` (bound 30).

**Verdict:** legal unreachable, not a bug.

**Root cause.** The precondition is `colloc_at_th && colloc_starved && injas_token`. With `INJAS_THRESHOLD = 2` that means **3 coloc-starved cycles in a row** (2 to reach the threshold, plus the current one).
- Coloc (egress → own TGR / CSB) is starved only in a cycle where a vring message is dropping into that TGR / CSB on the same port (`dn_tgr_gnt[1] = !dn_tgr_req[0] && dn_tgr_req[1]`, `cms/cms_top.sv`). Any cycle without such a drop is coloc progress and clears `colloc_cnt`.
- The coloc request cannot pause and resume to keep the count: the egress holds its output until it is accepted (confirmed by the proof).
- So the assert can only fire if the upstream nodes in that direction can deliver **≥ 3 back-to-back drops** into that TGR / CSB, i.e. hold ≥ `INJAS_THRESHOLD+1` credits for it. Further credits only come back after the TGR / CSB has drained a message and the credit has travelled the credit ring (many cycles).

| Instance (coloc checks on) | Upstream in that direction | Credits into that TGR / CSB | Coloc grab reachable? |
|---|---|---|---|
| **D1 col0 SCMS row1, DN** | row 0 only (row 0 sinks all UP arrivals, nothing U-turns) | 2 (`MAX_CSB_CREDITS_PER_EGRESS`) | **no (proven)** |
| **D1 row2 CRS, UP** | row 3 only (row 3 sinks all DN arrivals) | 2 | **no (same argument; was bounded at 30)** |
| D1 col0 SCMS row1, UP | rows 2, 3 | 4 | yes |
| D1 row2 CRS, DN | row 0, row 1 egress, row 1 TA | 6 | yes |
| D1 bufferless row 0 UP / row 3 DN | the other 3 rows | ≥ 6 | yes |
| D2 SCMS / SCRS | many hops | up to 21 / 23 | yes |

**Fix (applied)**

| File | Change |
|---|---|
| `common/injection_anti_starvation.sv` | New `parameter ENABLE_COLLOC_GRAB_CHECK = 1`; `gen_colloc_grab` (`AST_colloc_starved_grabs_token`) is now built only if `ENABLE_GRAB_CHECKS && ENABLE_COLLOC_CHECKS && ENABLE_COLLOC_GRAB_CHECK` |
| `cms/cms_top.sv` | `down_dirn`: `.ENABLE_COLLOC_GRAB_CHECK (!INJAS_D1_C0)` |
| `cms/crs_top.sv` | `msg_up_dirn`: `.ENABLE_COLLOC_GRAB_CHECK (IS_CRS_IN_D2)` |

All other coloc checks (inc / clr / hold) and the ring grab checks on these two instances are unchanged: they are reachable.

**Remaining bounded (6, kept, reachable but deep):** D1 col0 row1 SCMS `down_dirn` and D1 row2 CRS `msg_up_dirn`: `grab_only`, `grab_sends`, `ring_starved_grabs`. They need row 0 (resp. row 3) to send 2–3 messages back-to-back past the hop while the hop itself has a ring message waiting, and the token to reach the hop before a free slot. Row 3 (resp. row 0) is a bufferless destination with no credit limit, so this is possible; it is only deep (~35–45 cycles of `mesh_top`).

**Caveat:** relies on `MAX_CSB_CREDITS_PER_EGRESS = 2` and `INJAS_THRESHOLD = 2`. If the upstream credit pool into these two ports reaches `INJAS_THRESHOLD+1`, remove the guard.

**Verification:** `slang` on `injection_anti_starvation` with `ENABLE_COLLOC_CHECKS=1 ENABLE_COLLOC_GRAB_CHECK=0`: 0 errors; `slang --parse-only --single-unit common/mesh_defines.sv cms/cms_top.sv cms/crs_top.sv cms/crs_bufferless.sv`: 0 errors.

**Expected after re-run:** both coloc-grab preconditions gone; only the 6 ring-grab covers above may remain bounded.

---

## 20a. InjAS asserts vacuous on D1 instances – guarded per instance

**Source:** D1 regression after #20. No assert failed; 118 `precondition1` covers and 4 `gen_injas_chk` covers were proven unreachable, i.e. those asserts were vacuous on those instances.

**Why each group is unreachable (all legal)**

| Instances | Unreachable | Reason |
|---|---|---|
| all `credit_*`, `left_dirn`, `right_dirn` | coloc checks | `colloc_tgr_req/gnt` tied to 0 |
| D1 col1 SCMS msg up/dn | coloc checks, alt | coloc starves only when the vring drops into the TGR; col1 has no such traffic |
| bufferless row 0 `msg_up`, row 3 `down` | ring inc/clr, ring grab, alt | half-ring end in that direction: no destination, `valid_out` never 1 |
| every CRS msg up/dn | alt | ring and coloc requester are the same egress output (no TA), so `ring_starved && colloc_progress` cannot happen |
| D1 col0 SCMS `credit_dn`, row 2 `credit_up` | ring inc, grabs | upstream node is bufferless (credit returns tied 0): slot always free |
| D1 col0 SCMS `left_dirn` | all ring checks | col0 left output is coloc-left only, never on the hring (log #19) |
| D1 col0 SCMS `credit_left` | all ring checks | col0 TA is fed only from the ASF side; never returns credits left |
| D1 col0 `credit_right`, col1 `credit_left` | ring inc, grabs | nothing injects upstream |
| D1 col1 `credit_right` | grabs | starves, but always for fewer than `INJAS_THRESHOLD` cycles |
| D1 col0 SCMS `gen_injas_chk` | `COV_injas_both_at_th`, `COV_injas_grab_both_starved` | per cycle: a drop starves coloc but frees the slot (ring progress); a passing msg starves ring but lets coloc in; so both never starve together and both counters can't be at threshold |

**Fix:** new enable parameters in `injection_anti_starvation` (same pattern as `ENABLE_SLOT_CHECKS`), set per instance.

| Parameter (default) | Guards |
|---|---|
| `ENABLE_RING_CHECKS` (1) | `AST_ring_cnt_clr_on_ring_progress`, `AST_ring_cnt_hold_when_ring_idle` |
| `ENABLE_RING_STARVE_CHECKS` (1) | `AST_ring_cnt_inc_on_ring_starve`; with GRAB: `AST_ring_starved_grabs_token` |
| `ENABLE_GRAB_CHECKS` (1) | `AST_grab_only_at_threshold`, `AST_grab_sends_reserve_req` |
| `ENABLE_COLLOC_CHECKS` (0) | coloc inc/clr/hold; with GRAB: `AST_colloc_starved_grabs_token` |
| `ENABLE_ALT_CHECK` (0) | `AST_alt_starve_no_accumulate` |
| `ENABLE_COLLOC_GRAB_CHECK` (1) | added in #20 (coloc grab): additionally gates `AST_colloc_starved_grabs_token` |

`AST_cnt_saturate` stays unconditional.

| File | Instance | Setting |
|---|---|---|
| `cms/cms_top.sv` | `msg_up_dirn`, `down_dirn` | COLLOC = ALT = `(D1 && col0) \|\| D2` |
| `cms/cms_top.sv` | `credit_dn_dirn` | RING_STARVE = GRAB = `!(D1 && col0)` |
| `cms/cms_top.sv` | `left_dirn` | RING = RING_STARVE = GRAB = `!(D1 && col0)` |
| `cms/cms_top.sv` | `credit_left_dirn` | RING = `!(D1 && col0)`; RING_STARVE = GRAB = `!D1` |
| `cms/cms_top.sv` | `credit_right_dirn` | RING_STARVE = `!(D1 && col0)`; GRAB = `!D1` |
| `cms/crs_top.sv` | `msg_up_dirn`, `down_dirn` | COLLOC = 1 |
| `cms/crs_top.sv` | `credit_up_dirn` | RING_STARVE = GRAB = `IS_CRS_IN_D2` |
| `cms/crs_bufferless.sv` | `msg_up_dirn` | RING = RING_STARVE = `MY_ROW != 0`; COLLOC = 1 |
| `cms/crs_bufferless.sv` | `down_dirn` | RING = RING_STARVE = `MY_ROW != NUM_ROWS-1`; COLLOC = 1 |

`COV_injas_both_at_th` / `COV_injas_grab_both_starved`: the `gen_injas_chk` block is no longer in `cms/cms_top.sv` (removed by the user), so nothing to delete.

**Scope:** settings are derived from the D1 report only. The D2 / D3 report was handled afterwards in #20 ("D2 / D3 regression"), which also replaced the `left_dirn`, `credit_left_dirn`, `credit_right_dirn` and `credit_dn_dirn` expressions above with the `INJAS_*` selectors.

**Verification:** `slang` on `injection_anti_starvation` with default and with `COLLOC=ALT=1, RING=GRAB=0`: clean. Standalone `crs_*` / `cms_top` builds stop on pre-existing library-order errors; no diagnostic mentions the new parameters.

**Expected after re-run (D1):** no unreachable InjAS `precondition1`; every remaining InjAS assert has a reachable trigger.

---

## 21. CSB depth – own colloc credit counted once per FIFO (D2 24 → 23, D1 10 → 9)

**FSDB:** none (depth review; 18b noted ~1 entry of headroom).

**Root cause:** the CSB FIFO is chosen only by `src_agt` (`cms/crs_csb.sv:64-92`: agt1 → `csb_fifo_left`, agt0 → `csb_fifo_right`). The own egress colloc credit is split per direction (`MAX_CSB_CREDITS_PER_EGRESS>>1` each, `cms/crs_egress.sv:260-261`), agt0 colloc leaves UP and agt1 DN, and the CSB returns them per agent (`crs_csb.sv:366-386`: agt0 → `colloc_return_up`, agt1 → `_dn`). So only 1 own credit can reach each FIFO; the old formulas counted both. All other credits are per destination row and can all land in one FIFO.

| CSB | Need per FIFO | Old | New |
|---|---|---|---|
| D2 SCRS hops 1/2/5/6 | 4 SCMS × (egress 2 + TA 2) + 3 other SCRS × 2 + own 1 = **23** | 24 | 23 |
| D1 col0 row2 | rows 0/1/3 egress 3 × 2 + col0 TA 2 + own 1 = **9** | 10 | 9 |

**Changes**

| File | Line | Change |
|---|---|---|
| `mesh/sva/mesh_top.sv` | 916-917 | D1 `CSB_BUFFER_DEPTH`: `(NUM_ROWS + NUM_CMS_PER_COL_D1)*MAX_CSB_CREDITS_PER_EGRESS` → `(NUM_ROWS-1)*MAX_CSB_CREDITS_PER_EGRESS + NUM_CMS_PER_COL_D1*MAX_CSB_CREDITS_PER_TA + (MAX_CSB_CREDITS_PER_EGRESS>>1)` = 9 |
| `mesh/sva/mesh_top.sv` | 2632 | `D2_CSB_BUFFER_DEPTH` last term `2*(MAX_CSB_CREDITS_PER_EGRESS >> 1)` → `(MAX_CSB_CREDITS_PER_EGRESS >> 1)` = 23 |
| `cms/crs_csb.sv` | end of module | New `COV_csb_left_full` / `COV_csb_right_full` (there was no CSB full cover) |

**Notes**
- `csb_fwd_prog_safety` `MAX_COUNT` = depth, so it tightens to 23 / 9 automatically.
- The full covers are reachable because `agt0/agt1_drop_ready_in` are unconstrained top-level inputs (no `ASM` found), so the agents can back-pressure the CSB. They need the whole per-FIFO pool (23 / 9 messages with the same `src_agt`), so expect them deep. If either stays unreachable, the depth is still over-sized or a credit path is missing.
- FIFO overflow asserts remain commented; an under-sized CSB would show as a `csb_fwd_prog_safety` / slot failure.

**Verification:** `slang` on `crs_csb` with depth 23 (D2) and 9 (D1): only the pre-existing `common/rr_arb.sv:82` error.

**Re-run:** `csb_fwd_prog_safety` (D1 col0 row2, D2 hops 1/2/5/6) and the new CSB full covers.

---

## Checker / environment changes in the same period (for context)

| Change | File | Why |
|--------|------|-----|
| Added per-slot `AST_slot_msg_in_eventually_out` (message written into slot *i* is eventually read from slot *i*) under `ENABLE_SLOT_CHECKS` | `cms/dual_wr_fifo.sv`, `mesh/sva/fifo.sv` | Per-message liveness inside FIFOs; this is what caught #4, #6 and #7 |
| `egress_fifo_per_diff_dst`: `.ENABLE_SLOT_CHECKS (IS_CMS_IN_D2 \|\| (IS_CMS_IN_D1 && MY_COLUMN == 0))` | `cms/cms_egress.sv` | D1 col1 / D3 SCMS route every message to their own row 1, so those FIFOs are never written (18 vacuous covers removed) |
| Egress vs TA arbitration asserts wrapped in `gen_arb_chk` with `parameter ENABLE_CHECKS` | `common/vring_inter_queue_arbitration.sv` | Asserts kept only where contention is reachable |
| `vring_inter_queue_arbitration #(.ENABLE_CHECKS((IS_CMS_IN_D1 && MY_COLUMN==0) \|\| IS_CMS_IN_D2))` (up and dn) | `cms/cms_top.sv` | Same reason (D1 col1 / D3 egress never injects non-colloc) |
| TGR buffer-full covers wrapped in `gen_buf_full_cov` (`IS_CMS_IN_D2 \|\| (IS_CMS_IN_D1 && MY_COLUMN==0)`) | `cms/cms_tgr.sv` | D1 col1 / D3 TGR FIFOs hold at most 1–2 messages (colloc credits), so these covers are unreachable there |

## Next steps
1. Re-run JasperGold for all of the items above: the D1 col0 egress/TA checks, D2 egress slot checks (all indices), D2 TA/CSB `fwd_prog`, and the InjAS checkers (`u_injas_chk`).
2. Open item: when InjAS reserves a slot, give it to the requester that actually starved (egress vs TA). It is not fixed and was seen in #1 and #3.
3. Open item: check that the D1/D3 CSB depths cover their credit budget, as was done for D2 in #2.
4. Pre-existing slang warning in `cms/crs_top.sv` line 276: `dn_colloc_csb_req` is used before it is declared (opportunistic-switch path).
5. ~~Open item~~ **Fixed in #13.** (same class as #12c, D1): the D1 col0 TA (row 1) only turns D2→D1 traffic, and `ASM_d2_out_ta_when_indirect` (`NUM_ROWS_D1 = 2*NUM_ROWS = 8`) limits it to `dst_row ∈ {0, 2, 3}`. None of these rows ever gives a credit back to the TA:
   - rows 0 and 3 are `crs_bufferless`, whose credit-return outputs are tied to `'0` (`cms/crs_bufferless.sv:203-204`);
   - row 2 is a `crs_csb`, which returns with `src = CSB`, but the D1 TA only counts returns with `src == TGR` (`cms/cms_top.sv:292`, D1 branch of `cms_ta` uses `TGR2TA_credit_counter` only). The return is also addressed by `src_row` (the D2 source hop), not the TA's row.
   So each row starts with `MAX_TGR_CREDITS_PER_TA = 2` credits and never gets any back: after 2 turns to a row the TA can never send to that row again. `ta_fwd_prog_safety` hides it (no credit = stall). This is probably why the D1 `COV_ta_credit_returned` is commented out. Confirm with `COV_ta_credit_exhausted` / the liveness assert at D1 col0 before fixing.
   - Probe covers added in `cms/cms_ta.sv` (`gen_d1d3_credit`, D1 col0 TA only, no fix yet). Expected if the bug is real: `COV_d1_ta_csb_return_dropped`, `gen_d1_credit_probe[r].COV_d1_ta_credit_exhausted_row` and `COV_d1_ta_blocked_row` **covered**; `COV_d1_ta_any_tgr_return` and `COV_d1_ta_credit_recovered_row` **unreachable** (r = 0, 2, 3).
   - **Result (confirmed):** `COV_d1_ta_csb_return_dropped` covered; `COV_d1_ta_credit_exhausted_row` and `COV_d1_ta_blocked_row` covered for rows 0, 2, 3; `COV_d1_ta_any_tgr_return` and `COV_d1_ta_credit_recovered_row` (all rows) unreachable. The D1 col0 TA loses its credits for every destination row permanently and a message can wait there forever. Bug confirmed; fix pending.
6. Open item: in a middle hring column a turned message would only ever arrive on the port that rejects its tag (accept needs the edge U-turn). Today only edge TAs are used, so this is latent.
7. Pre-existing slang error in `common/rr_arb.sv:82` (`!|req`): slang rejects the unparenthesised unary-reduction-after-`!`; JasperGold accepts it.
