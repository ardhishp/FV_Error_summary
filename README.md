# Mesh FV – Change Table (file / line / before → after / property / reason)

Built from `FV_failure_debug_log.md` items #1–#16. Items #11–#16 come from the cover-debug chat sessions of 2026-12-02 onwards.
Line numbers were checked against the current code on 2026-12-03 (#16 on 2026-12-13). Path prefix `mesh_top.` is dropped in the Property column.
JasperGold re-runs are pending for every item.

The tables give the short version. For review, the section **[Failure and fix rationale, item by item](#failure-and-fix-rationale-item-by-item)** at the end explains each item: what failed, why it failed, why this fix was chosen, and what it does not change.

## Design / model fixes

| # | File | Line(s) | Before | After | Property that triggered it | Why |
|---|------|---------|--------|-------|----------------------------|-----|
| 1 | `mesh/sva/mesh_ring.sv` | 99–101 (`injas_reserve_req_dir1`) | `{(dir1[N-2:1] \| req_in[N-2:1]), 2'b0}` (bit 0 request dropped) | `{(dir1[N-2:1] \| req_in[N-2:1]), req_in[0], 1'b0}` | `D1_SCMS_COL[0].D1_SCMS_ROW[1]…cms_egress_inst…egress_fwd_prog_safety_loc.ASR_SAFETY_count_must_not_cross_max` (`D1_egresss.fsdb`) | A reserve request from the sink-edge hop was never forwarded, so the InjAS token was lost forever |
| 1 | `mesh/sva/mesh_ring.sv` | 102–104 (`injas_reserve_req_dir2`) | same, `{(dir2[N-2:1] \| req_in[2N-2:N+1]), 2'b0}` (`req_in[N]` dropped) | `… req_in[N], 1'b0}` | same | Same, other half-ring |
| 3 | `mesh/sva/mesh_ring.sv` | 100–101, 103–104 | no term for `req_in[N-1]` / `req_in[2N-1]` | `\| ({{(N-1){1'b0}}, req_in[N-1]} << (N-1))` (and `req_in[2N-1]`) | same egress `fwd_prog` (`Domain1_egr.fsdb`, after #1) | A request from the acking-edge hop was dropped; it now loops back so that hop acks itself and releases the token |
| 2 | `mesh/sva/mesh_top.sv` | 2614–2620 | – | `D2_NUM_SCRS_HOPS`, `D2_NUM_SCMS_HOPS`, `D2_CSB_BUFFER_DEPTH` (= 24) computed from the credit budget | `D2_ECRS_COLUMNS[0].D2_ECRS_ROWS[0].ecrs_inst.crs_sb_inst.csb_fwd_prog_safety.ASR_SAFETY_count_must_not_cross_max` | The CSB FIFO (12) was smaller than the credits that can target it (24), so it overflowed |
| 2 | `mesh/sva/mesh_top.sv` | 2635 | D2 `crs_top` used the default depth | `.CSB_BUFFER_DEPTH (D2_CSB_BUFFER_DEPTH)` | same | Same |
| 2 | `cms/crs_csb.sv` | 54 | `CSB_BUFFER_DEPTH_EFF = IS_CRS_IN_D2 ? 12 : CSB_BUFFER_DEPTH` | `CSB_BUFFER_DEPTH_EFF = CSB_BUFFER_DEPTH` | same | Remove the hard-coded 12 |
| 4 | `cms/crs_csb.sv` | 244, 327 | `{2{\|req}} && {ae_req, ta_req}` | `{2{\|req}} & {ae_req, ta_req}` | `D1_SIDE_D2_SCMS_COL[2].D1_SIDE_D2_SCMS_ROW[0]…egress_fifo_per_diff_dst.gen_slot_chk.gen_slot[0].AST_slot_msg_in_eventually_out` (FIFO[1]) | Logical `&&` gives a 1-bit result, which becomes `2'b01`, so every return went to the TA with 0 credits |
| 4 | `cms/crs_csb.sv` | 179, 189 (acc decrement) | `.dst == CRS_EGRESS` | `.dst != TA` | same | Returns to SCMS hops (`CMS_EGRESS`) were never subtracted |
| 4 | `cms/cms_tgr.sv` | 540, 624 | `&&` | `&` | same | Same bug as in `crs_csb` |
| 4 | `cms/cms_tgr.sv` | 472, 482 (acc decrement) | `.dst == CMS_EGRESS` | `.dst != TA` | same | Returns to SCRS hops (`CRS_EGRESS`) were never subtracted |
| 5 | `cms/cms_ta.sv` | 130, 171 | – | new `fifo_rd_data_next`, connected to `.rd_data_next` | `D1_SIDE_D2_SCMS_COL[2].D1_SIDE_D2_SCMS_ROW[0]…cms_ta_inst…ta_fwd_prog_safety.ASR_SAFETY_count_must_not_cross_max` | – |
| 5 | `cms/cms_ta.sv` | 296, 311 | `dn/up_msg_out <= fifo_rd_data[i]` | `dn/up_msg_out <= fifo_rd_data_next[i]` | same | On a pop + grant in the same cycle the TA latched the old head, so one message was sent twice and the symbolic message was lost |
| 6, 7 | `cms/crs_top.sv` | 286 | `vring_up_ready_out = csb_up_ready_out` | `= csb_up_ready_out && up_colloc_csb_gnt[0]` | D2 hop0 egress FIFO[5] `gen_slot[1].AST_slot_msg_in_eventually_out` | The SCRS acked a passing ring message when its own egress won the CSB mux, so the message was dropped |
| 6, 7 | `cms/crs_top.sv` | 387 | `vring_dn_ready_out = csb_dn_ready_out` | `= csb_dn_ready_out && dn_colloc_csb_gnt[0]` | D2 hop0 egress FIFO[4] `gen_slot[1].AST_slot_msg_in_eventually_out` | Same, DN direction |
| 8 | `cms/crs_csb.sv` | 211, 212, 294, 295 | `!(… && dst_rowid == i && (num_credits == acc[i]))` | `!(… && dst_rowid == i)` | `D1_SCMS_COL[0].D1_SCMS_ROW[2]…crs_sb_inst.csb_fwd_prog_safety.ASR_SAFETY_count_must_not_cross_max` | A new request could load `acc` while the previous return was still being accepted, so credits were returned twice. `acc` wrapped to 127, the egresses were over-credited and the FIFO overflowed |
| 8 | `cms/cms_tgr.sv` | 507, 508, 591, 592 | same term | removed | same pattern | Same double return |
| 8 | `cms/cms_ta.sv` | 364, 423 | `… && (num_credits == ta2tgr_credits_acc[i])` | removed | same pattern | Same double return |
| 9 | `mesh/sva/asf.sv` | 19 | – | `parameter EDGE_COL = 0` | `D1_SCMS_COL[1].D1_SCMS_ROW[1]…egress_fifo_per_colloc_up_dst.gen_slot_chk.gen_slot[0].AST_slot_msg_in_eventually_out`; `…cms_tgr_inst.symb_msg_will_eventually_get_out_of_tgr` | Each ASF needs to know which D1/D3 column it serves |
| 9 | `mesh/sva/asf.sv` | 50–52 | `SRC_COLID_BIAS = RIGHT ? ((MY_COL==NUM_COLS_D1) ? 'd0 : MY_COL-1) : (MY_COL+1)` (DST likewise) | `IS_D12_ASF`; the D1/D3-side term now uses `EDGE_COL` | same | Every D1–D2 ASF assumed column 0, and every D3–D2 ASF assumed column 5, so D1 col1 and D3 col6 never got ASF credits back |
| 9 | `mesh/sva/mesh_top.sv` | 1285, 1313 | – | `.EDGE_COL (colid)` | same | D12 ASF `[colid]` sits on D1 column `colid` |
| 9 | `mesh/sva/mesh_top.sv` | 2270, 2298 | – | `.EDGE_COL (NUM_COLS_D1+2+(NUM_COLS_D32-1-colid))` | D3 col6 row1 egress slot check (bounded) | D32 ASF `[0]` serves col 6, `[1]` serves col 5 |
| 10 | `common/injection_anti_starvation.sv` | 40–41 | – | `injas_starved`, `injas_progress = (any progress) && !injas_starved` | `D1_SCMS_COL[0].D1_SCMS_ROW[1]…cms_ta_inst.genblk4.gen_ta_fwd_prog_sweep[118].ta_fwd_prog_safety.ASR_SAFETY_count_must_not_cross_max` | A colloc grant reset the shared counter, which hid vring starvation of the TA |
| 10 | `common/injection_anti_starvation.sv` | 47, 88, 98 | `(valid_out && ready_in) \|\| (colloc_tgr_req && colloc_tgr_gnt)` | `injas_progress` | same | Counter reset, `reserve_req_out` and the token grab now all use the same rule |
| 12b | `cms/cms_egress.sv` | 269, 336, 340 | `(rowid == 0) \|\| (rowid == 3)` (credit freeze / bypass) | `!IS_CMS_IN_D2 && ((rowid == 0) \|\| (rowid == 3))` | `cms_tgr_inst.gen_buf_full_cov.COV_tgr_all_buffers_congested` (D2 hops 0/3) | The D1/D3 bufferless-row bypass was also applied in D2, where hops 0 and 3 are SCMS hops with real FIFOs, so senders there needed no credit |
| 12b | `cms/crs_egress.sv` | 239, 316, 320 | same | `!IS_CRS_IN_D2 && (…)` | same | Same |
| 12c | `cms/crs_csb.sv` | 142–145 | `CSB2TA_credit_return` keyed on `fixed_sb.src_row` | keyed on `var_sb.hop_src` (unconditional since #13) | `cms_ta_inst.gen_ta_credit_cov.gen_d2_credit.COV_ta_credit_returned` (D2) | `src_row` is the agent's row, not the row/hop of the TA that turned the message, so the credit went to the wrong place |
| 12c | `cms/cms_tgr.sv` | 390–391, 397–398, 403, 415 | – | `right_in_var_sb` / `left_in_var_sb`: the received `var_sb`, captured before `hop_src` is overwritten | same | Keep the TA's `hop_src` for the credit return |
| 12c | `cms/cms_tgr.sv` | 436–437 | `TGR2TA_credit_return` keyed on `fixed_sb.ta_row` | `IS_CMS_IN_D2 ? *_in_var_sb.hop_src : fixed_sb.ta_row` | same | `ta_row` is pinned to 1 for D1/D3→D2 turns, so the return went to the wrong hop |
| 12c | `cms/cms_ta.sv` | 213–215 | D2 counter added only `CSB2TA_credit_return_*` | also adds `TGR2TA_credit_return_*` (matched on `src_crsid`) | same | The D2 TA ignored TGR-sourced returns |
| 13 | `cms/cms_ta.sv` | 180 | – | `localparam bit D1_BUFLESS_DST = IS_CMS_IN_D1 && MY_COLUMN==0 && (rowid==0 \|\| rowid==3)` | `D1_SCMS_COL[0].D1_SCMS_ROW[1]…cms_ta_inst.symb_msg_will_eventually_get_out_of_ta`; probe covers `COV_d1_ta_credit_recovered_row` unreachable | Rows 0/3 are bufferless and never return credits |
| 13 | `cms/cms_ta.sv` | 185 | `else begin` (always counted) | `else if (!D1_BUFLESS_DST) begin` | same | Freeze the counter for bufferless rows so it cannot wrap |
| 13 | `cms/cms_ta.sv` | 191 | D1 counter added only `TGR2TA_credit_return_*` | `+ (IS_CMS_IN_D1 && CSB2TA_credit_return_*.valid && src_rowid == rowid) ? num_credits : 0` | same | Row 2 is a CSB; its returns (`src = CSB`) were dropped |
| 13 | `cms/cms_ta.sv` | 197 | `TGR2TA_credit_avail = (counter != 0 && …)` | `= D1_BUFLESS_DST \|\| (…)` | same | Bufferless rows always sink, matching the egress bypass |
| 15 | `cms/cms_tgr.sv` | 73 | `TGR_BUFFER_DEPTH_EFF = IS_CMS_IN_D2 ? 12 : 4` | `= IS_CMS_IN_D2 ? 22 : ((IS_CMS_IN_D1 && MY_COLUMN==0) ? 8 : 4)` | `D1_SCMS_COL[0].D1_SCMS_ROW[1]…egress_fifo_per_colloc_dn_dst.gen_slot_chk.gen_slot[1].AST_slot_msg_in_eventually_out` (`C0R1_egr_fifo_eve_out.fsdb`) | The TGR colloc FIFO (4) was smaller than its credit budget (7), so it overflowed and the egress's message was lost. D2 budget is 22, D1 col0 is 8. **Superseded by #16** (localparam removed) |
| 16 | `cms/cms_tgr.sv` | ~73 (old) | `localparam TGR_BUFFER_DEPTH_EFF = …` | removed | TGR `COV_*_after_*_buffer_full` hit in ~5 cycles | Depth now comes per instance from `mesh_top` through the existing `TGR_BUFFER_DEPTH` parameter |
| 16 | `cms/cms_tgr.sv` | ~115 (old) | `assign fifo_empty[MY_COLUMN] = 1'b1;` | removed (moved into the generate) | same | Avoids a double driver with the new own-column tie-offs |
| 16 | `cms/cms_tgr.sv` | 212–213 | `if (colid != MY_COLUMN)` | `if ((colid != MY_COLUMN) && (colid != NUM_COLS_D1) && (colid != (NUM_COLS_D1+NUM_COLS_D2+1)))` | same | No per-column FIFO for the ASF columns 2 and 4 (unreachable by assumption) |
| 16 | `cms/cms_tgr.sv` | 229–234 | – | `else if (colid != MY_COLUMN)`: tie `fifo_rd_data/full/empty/almost_empty` | same | ASF-column slots are still read by arbiters and covers, so they must be driven |
| 16 | `cms/cms_tgr.sv` | 236–240 | `fifo_full/rd_data/almost_empty[MY_COLUMN]` undriven | tied off in the own-column (`else`) branch | same | Undriven bit was a free input, so `(\|fifo_full)` covers were hit falsely |
| 16 | `cms/cms_tgr.sv` | 216, 244, 259 | `.DEPTH (TGR_BUFFER_DEPTH_EFF)` | `.DEPTH (TGR_BUFFER_DEPTH)` | same | Per-instance credit budget |
| 16 | `mesh/sva/mesh_top.sv` | 617–619 | D1 SCMS TGR depth (any value was ignored by `cms_tgr`) | `(colid == 0) ? ((NUM_ROWS-1)*MAX_CSB_CREDITS_PER_EGRESS + MAX_TGR_CREDITS_PER_EGRESS) : MAX_TGR_CREDITS_PER_EGRESS` (8 / 2) | same | Worst-case credits per FIFO |
| 16 | `mesh/sva/mesh_top.sv` | 1034–1035, 2025–2026 | D2 SCMS TGR depth (ignored by `cms_tgr`) | D2 expression = 21 | same | 3 SCMS × (2+2) + 4 SCRS × 2 + 1 own colloc |
| 16 | `mesh/sva/mesh_top.sv` | 1840–1842 | TGR depth (ignored by `cms_tgr`); `.TA_BUFFER_DEPTH (NUM_COLS_D32*MAX_TA_CREDITS_PER_TGR)` = 12 | `.TGR_BUFFER_DEPTH (MAX_TGR_CREDITS_PER_EGRESS)` = 2; `.TA_BUFFER_DEPTH (MAX_TA_CREDITS_PER_TGR)` = 4 | same | D3 TGR sees only its own egress; TA depth equals its credit count |

## Checker / cover changes

| # | File | Line(s) | Before | After | Property | Why |
|---|------|---------|--------|-------|----------|-----|
| env | `cms/dual_wr_fifo.sv` | 4, 103–107 | – | `parameter ENABLE_SLOT_CHECKS = 0`; per-slot `AST_slot_msg_in_eventually_out` | new check | Per-message liveness inside each FIFO; this check caught #4, #6, #7, #9 and #15 |
| env | `mesh/sva/fifo.sv` | 4, 81–84 | – | same | new check | Same, for single-write FIFOs |
| env | `cms/cms_egress.sv` | 214 | – | `.ENABLE_SLOT_CHECKS (IS_CMS_IN_D2 \|\| (IS_CMS_IN_D1 && MY_COLUMN == 0))` | egress diff-dst slot checks (vacuous) | D1 col1 and D3 never write these FIFOs |
| env | `cms/cms_egress.sv` | 231, 247 | – | `.ENABLE_SLOT_CHECKS (1)` | egress colloc slot checks | Colloc FIFOs are used everywhere |
| env | `common/vring_inter_queue_arbitration.sv` | 4, 102–120 | – | `parameter ENABLE_CHECKS = 1`; `gen_arb_chk` with `AST_ta/egr_req_with_credit_and_prio_gets_gnt`, `AST_ta/egr_loser_gets_gnt_next` | new egress-vs-TA arbitration checks | Arbitration fairness |
| env | `cms/cms_top.sv` | 449, 619 | – | `.ENABLE_CHECKS ((IS_CMS_IN_D1 && MY_COLUMN==0) \|\| IS_CMS_IN_D2)` | same (vacuous elsewhere) | Contention is only reachable there |
| env | `cms/cms_tgr.sv` | 772 | covers always instantiated | `generate if (IS_CMS_IN_D2 \|\| (IS_CMS_IN_D1 && MY_COLUMN==0)) begin : gen_buf_full_cov` | `COV_*_valid_out_after_*_buffer_full` failing at D1 col1 / D3 col6 | Those TGR FIFOs hold at most 1–2 messages (colloc credits), so the covers can never be hit |
| 11 | `cms/cms_ta.sv` | 559–561 | `COV_symb_msg_entered_ta: symb_msg_in && (… accept of symb …)` | `symb_msg_in &&` removed | `COV_symb_msg_entered_ta` bounded 20–24 | `symb_msg_in` goes high the cycle after the accept, so the cover needed a second symbolic message, which the environment forbids |
| 11 | `cms/cms_ta.sv` | 582, 584, 587, 589 | `COV_symb_presented[_tagged]_left/right: symb_msg_in && …` | `symb_msg_in &&` removed | `COV_symb_presented_*` bounded 20–51 | Same impossible gate |
| 11b | `cms/cms_ta.sv` | 583, 588 | `COV_left/right_nexthop_*ta: symb_msg_in && valid && next_hop == *_TA` | `valid && next_hop == *_TA` | `COV_left/right_nexthop_*` bounded 36–60 | The gate did not match the cover's intent (tagging check) and duplicated `COV_ta_*_presented` |
| 12a | `cms/cms_ta.sv` | 581, 586 | tagged covers on both sides (`MY_COLUMN != 0` guard) | `if (ASF_ON_RIGHT) gen_left_tagged_covs else gen_right_tagged_covs` | tagged covers bounded at D2 hops 0/7 (left) and 3/4 (right) | The wrong tag can never arrive at that TA, so these were illegal covers |
| 12b | `cms/cms_tgr.sv` | 795 | `COV_tgr_all_buffers_congested` | removed (one-line comment with reason) | `COV_tgr_all_buffers_congested` bounded ×5 | Three full FIFOs need more messages than the credit budget allows |
| 12c | `cms/cms_ta.sv` | 634 | D2 `COV_ta_credit_returned` counted CSB returns only | also counts `TGR2TA_credit_return_*` | `COV_ta_credit_returned` (D2) bounded | Matches the #12c counter fix |
| 13 | `cms/cms_ta.sv` | 612 | D1 `COV_ta_credit_returned` commented out | re-enabled; fires on TGR or CSB returns | – | Reachable after the #13 fix |
| 13 | `cms/cms_ta.sv` | 620–627 | – | probe covers `COV_d1_ta_csb_return_dropped`, `gen_d1_credit_probe[r].COV_d1_ta_credit_exhausted_row / _blocked_row / _recovered_row` (rows 0/3 skipped) | evidence for #13 | Proved that the D1 col0 TA lost its credits permanently |
| 14 | `cms/cms_ta.sv` | 544–548 | `COV_ta_left/right_presented` on both ports (`symb_msg_in` gate) | `if (ASF_ON_RIGHT) gen_left_presented_cov else gen_right_presented_cov`; no gate | `COV_ta_right_presented` (D1 col0) unreachable; `COV_ta_left/right_presented` (D2) bounded 42–90 | Turned traffic arrives only on the accepting port; #12a had misread the ring slot order |
| 14 | `cms/cms_ta.sv` | 582, 587 | `COV_symb_presented_left/right` on both ports | moved into `gen_left/right_tagged_covs` | `COV_symb_presented_*` (non-accepting port) bounded / unreachable | Same reason |
| 14 | `cms/cms_ta.sv` | 622 | `COV_d1_ta_any_tgr_return` active | commented out with reason | `COV_d1_ta_any_tgr_return` proven unreachable | No D1 col0 destination row has a TGR |

## Reverted changes (not in the code)
| # | What | Why reverted |
|---|------|--------------|
| 8 | "Owled credits" rewrite (`*_owed`, `cap_credits`, `AST_*_no_credit_over_return_*`) in `crs_csb` / `cms_tgr` / `cms_ta` | Too much logic change; replaced by the one-term fix above |
| 15 | New `MAX_*_CREDITS` parameters in `cms_tgr` / `cms_top`; FIFO overflow asserts re-enabled in `dual_wr_fifo` / `fifo` | Replaced by literal depths; the overflow asserts stay commented out as requested |
| 15 | Literal `TGR_BUFFER_DEPTH_EFF` (22 / 8 / 4) | Replaced in #16 by the existing `TGR_BUFFER_DEPTH` parameter, set per instance in `mesh_top` |

---

## Failure and fix rationale, item by item

Terms used below:
- **Credit-fed FIFO:** the TGR and CSB FIFOs never push back (`ready_out = 1`). A sender may only send while it holds a credit for the destination row, and the credit comes back once the message leaves the FIFO. So the credits are the only thing that limits FIFO occupancy.
- **InjAS token:** the injection anti-starvation token on a ring. A starved node grabs it, raises a reserve request, the request travels round the ring, and the acking node releases an empty slot for it.
- **Slot check** (`AST_slot_msg_in_eventually_out`): every message written into FIFO slot *i* must eventually be read out. A lost message or a credit that never returns shows up here.
- **`fwd_prog` safety** (`ASR_SAFETY_count_must_not_cross_max`): a counter that runs while the symbolic message is waiting and is not stalled. It must not exceed MAX_COUNT.

### #1 – InjAS reserve request from the sink-edge hop dropped (`mesh_ring.sv`)
- **Failure:** the D1 col0 row1 egress `fwd_prog` counter reached 100. The UP vring was full, so the egress could only inject through InjAS. Row 1 took the token, but the reserved slot was won by the TA. Then row 0, a bufferless CRS at the **sink edge** of the UP half-ring, grabbed the token for its own starvation.
- **Root cause:** `g_injas_req_shift` shifted only the interior bits `[N-2:1]` of each half and filled bit 0 with `0`. A request raised at bit 0 (the sink-edge hop) was dropped. With no request in flight, no node acked, `flag_token_grabbed` stayed 1, and the token was gone for the rest of the run.
- **Why this fix:** the request bit must enter the shift path like every other hop's request. Putting `req_in[0]` (and `req_in[N]` for the other half) into the vacated position is the smallest change that makes the sink edge behave like an interior hop. InjAS itself is not changed.
- **Scope:** every `mesh_ring` instance (D1 vring, D12/D32 hrings). Behaviour is unchanged when the edge does not request.

### #2 – D2 CSB FIFO smaller than its credit budget (`mesh_top.sv`, `crs_csb.sv`)
- **Failure:** the D2 SCRS hop1 CSB `fwd_prog` failed. The left CSB FIFO took 2 writes and 1 read per cycle, filled at t=140, and a dual write overwrote slot 11, which held the symbolic message. The pointers then wrapped and the FIFO looked empty.
- **Root cause:** the CSB has no back-pressure and credits are not split per left/right side. One side can receive 4 SCMS × (egress 2 + TA 2) + 3 other SCRS × 2 + own colloc 2 = **24** messages, but the depth was hard-coded to 12 for D2.
- **Why this fix:** for a credit-fed FIFO, the only safe depth is the full credit budget. The depth is now computed in `mesh_top` from the credit parameters, so it follows any change to them. The hard-coded 12 in `crs_csb` is removed, so `CSB_BUFFER_DEPTH` is the only source of the depth. Lowering the credits was rejected because it changes traffic behaviour, not just the model's sizing.
- **Scope:** only the D2 CSBs (hops 1/2/5/6). The formal state grows; `csb_fwd_prog_safety` MAX_COUNT scales with the depth.

### #3 – InjAS reserve request from the acking-edge hop dropped (`mesh_ring.sv`)
- **Failure:** the same egress `fwd_prog` failed after #1. This time row 0 grabbed the token for **DN** starvation, and in DN row 0 is the **acking edge** itself.
- **Root cause:** its request appeared on `req_in[2N-1]`, which is not in the shift path. The token vector went to all zeros at t=230 and never came back.
- **Why this fix:** a request from the acking edge has nowhere to go except back to itself. The fix ORs `req_in[N-1]` / `req_in[2N-1]` into bit `N-1` of the shifted vector, so the edge sees its own request, acks it, and the bubble makes one lap before the token is released. This keeps the existing ack mechanism unchanged instead of adding a special-case release in InjAS.
- **Scope:** all `mesh_ring` instances. Cost is one bubble lap (about 8 cycles) when it happens. Not fixed: the reserved slot can still be taken by the TA instead of the starved egress.

### #4 – Credit returns sent to the TA with 0 credits / not subtracted (`crs_csb.sv`, `cms_tgr.sv`)
- **Failure:** the D2 hop0 egress FIFO[1] slot check failed. Hop 0 sent two messages to hop 1 (credits 2 → 0). Hop 1 drained them and returned credits, but the return arrived as `dst = TA, num_credits = 0`, so the egress counter stayed at 0 and slot 0 never drained.
- **Root cause (bug A):** `{2{|req}} && {ae_req, ta_req}` uses the logical `&&`. The result is 1 bit, which is widened to `2'b01`, so the TA slot was always picked even when only the egress had credits to return.
- **Root cause (bug B):** the accumulator decrement and request-clear matched only one egress type (`CRS_EGRESS` in `crs_csb`, `CMS_EGRESS` in `cms_tgr`). Returns to the other egress type were never subtracted, so once A is fixed they would be re-sent forever.
- **Why this fix:** `&` is the intended bitwise mask. `dst != TA` matches both egress types with one compare, because the only other destination is the TA.
- **Scope:** `cms_tgr` is shared with D1, so D1 egress returns are fixed too. More traffic now flows in formal, which then exposed #6/#7.

### #5 – TA output register latched the stale FIFO head (`cms_ta.sv`)
- **Failure:** the D2 hop0 TA `fwd_prog` counter reached 100. Message A was sent twice and the symbolic message behind it was never sent.
- **Root cause:** when the ring accepted A (pop) and the FIFO was granted again in the same cycle, `dn_msg_out <= fifo_rd_data` copied the head **before** the pop took effect, i.e. A again. The next pop then removed the symbolic message without sending it.
- **Why this fix:** `rd_data_next = mem[rd_ptr_next]` is the head after this cycle's pop: equal to `rd_data` when there is no pop, and the next entry when there is. This is the existing `dual_wr_fifo` port and the same pattern `crs_egress` already uses, so no new logic is added.
- **Scope:** all TAs; behaviour only differs in the pop-and-regrant cycle.

### #6 / #7 – SCRS acked a passing ring message (`crs_top.sv`)
- **Failure:** D2 hop0 egress FIFO[4] (DN) and FIFO[5] (UP) slot checks failed. Messages to hop 4 / hop 5 disappeared at intermediate SCRS hops (1/2 for DN, 6 for UP) and never returned credits.
- **Root cause:** in the cycle a passing message was on the ring, the local egress won the CSB mux (`colloc_csb_gnt = 10`). The CSB accepted the **egress** message and raised `csb_*_ready_out`, which `crs_top` passed straight to `vring_*_ready_out`. The ring took that as "passing message consumed", so it was dropped.
- **Why this fix:** the ring may only be acked when the ring input won the mux (`gnt[0]`). This mirrors the egress side, which already uses `gnt[1]`. A message addressed to this SCRS is unchanged because it wins `gnt[0]` when accepted.
- **Scope:** `crs_top` is also the D1 col0 row2 CRS. `crs_bufferless` was checked and is not affected.

### #8 – Credits returned twice (`crs_csb.sv`, `cms_tgr.sv`, `cms_ta.sv`)
- **Failure:** the D1 col0 row2 CSB `fwd_prog` failed. `acc[1]` and `acc[3]` underflowed to 127, returns of 7 credits followed, the egresses were over-credited, and the CSB FIFO overflowed and overwrote the symbolic message.
- **Root cause:** a row could raise a new return request in the same cycle its previous return was being accepted. The new request read the old `acc`, which still included the credits being returned. The guard `&& (num_credits == acc[i])` only blocked this when no new credit had arrived in the meantime.
- **Why this fix:** removing that one term makes the request-block condition identical to the accumulator-decrement condition. A row is blocked for exactly the cycle its own return is subtracted, and one cycle later `acc` is already correct. An "owed credits" rewrite was tried and reverted because it changed far more logic.
- **Scope:** the same pattern in all three credit-returning blocks. Cost: one idle cycle between back-to-back returns to the same row.

### #9 – ASF assumed the wrong D1/D3 column (`asf.sv`, `mesh_top.sv`)
- **Failure:** the D1 col1 row1 egress colloc-UP slot check failed (same at D3 col6). The TGR used its 2 ASF credits, the ASF forwarded the messages, but `asf2tgr_credits_acc` stayed 0, so the TGR, and behind it the egress colloc FIFO, were stuck.
- **Root cause:** `SRC_COLID_BIAS` / `DST_COLID_BIAS` were derived from the ASF's own column, written for the old topology with one ASF serving all D1 columns. With one ASF per column, every D1–D2 ASF thought it served col 0 and every D3–D2 ASF col 5. The col1 / col6 ASF ignored its own column's messages, and any return carried the wrong `dst_colid`.
- **Why this fix:** the ASF cannot work out its edge column from its own position, so `mesh_top`, which knows the wiring, passes it in as `EDGE_COL`. The D2-side term is unchanged. Col0 / col5 get the same value as before, so their behaviour is identical.
- **Scope:** also fixes TA pass-credits in the reverse direction via `DST_COLID_BIAS`.

### #10 – Colloc grants hid vring starvation (`injection_anti_starvation.sv`)
- **Failure:** D1 col0 row1 TA `fwd_prog` `sweep[118]` failed. The UP vring was full for ~1200 ns and InjAS (threshold 2) should have grabbed the token within one lap, but it waited until t=1210.
- **Root cause:** one starvation counter served both the vring path and the colloc path into the own TGR. Every colloc grant reset the counter or blocked the grab in that cycle. Formal lined the colloc grants up with every token arrival, so the vring starvation was never acted on.
- **Why this fix:** progress may reset the counter only when **no** requester is still starved (`injas_progress = any progress && !injas_starved`). The counter reset, `reserve_req_out` and the token grab all use the same rule. When nothing is starved, behaviour is unchanged.
- **Scope:** every InjAS instance (vrings, hrings, credit rings). **Open:** confirm whether the RTL resets on either path; if so, this is a real design starvation issue.

### #11 / #11b – Covers gated by `symb_msg_in` (`cms_ta.sv`, checker)
- **Failure:** `COV_symb_msg_entered_ta`, `COV_symb_presented_*` and `COV_*_nexthop_*` stayed bounded (20–60) and never resolved.
- **Root cause:** `symb_msg_in` goes high the cycle **after** the symbolic message is accepted. Requiring it together with the symbolic message on the input means a second copy must arrive while the first is still inside, which the environment forbids (one symbolic message in the mesh). Unreachability needs a mesh-wide invariant that induction does not find, so the tool reported bounded instead of unreachable.
- **Why this fix:** removing the gate makes each cover witness the event its comment describes (arrival, presentation, tagging). For the `nexthop` covers, the gate also turned a tagging check into a contention scenario that duplicated `COV_ta_*_presented`. Contention is still covered by `COV_msg_entered_ta`.
- **Scope:** checker only; no design behaviour changes.

### #12a / #14 – TA covers on the port that never receives turn traffic (`cms_ta.sv`, checker)
- **Failure:** tagged and "presented" covers on one port of each TA stayed bounded at D2 (42–90) and were proven unreachable at D1 col0.
- **Root cause:** on each 3-node folded hring, a turned message arrives **only** on the TA port facing away from the ASF (left if `ASF_ON_RIGHT`, else right), already tagged for that port. The other port only sees the node's own U-turned output, which never targets its own TA. The old `MY_COLUMN != 0` guard was wrong, because column 3 hosts TAs that accept on different sides. #12a fixed the tagged covers but misread the ring slot order (the first element of `{...}` is slot 5) and kept "presented" covers on both ports; #14 corrected that.
- **Why this fix:** select the cover side with `ASF_ON_RIGHT`, which is already a `cms_ta` localparam and is correct for all 5 TA instances. That removes only covers that are illegal by construction.
- **Scope:** checker only. Cover paths move under `gen_left/right_presented_cov` and `gen_left/right_tagged_covs`.

### #12b – D2 egress skipped credits for hops 0/3 (`cms_egress.sv`, `crs_egress.sv`, `cms_tgr.sv`)
- **Failure:** `COV_tgr_all_buffers_congested` stayed bounded at 5 instances (17–27).
- **Root cause, cover:** filling three TGR FIFOs at once needs more messages than the credits allow (D1 col0 8 against 12 needed; D2 22 against 36 needed), so the cover is unreachable.
- **Root cause, model bug:** at D2 hops 0/3 the cover looked reachable because the egress froze the credit counter and skipped the credit check for `rowid == 0 || rowid == 3`. That rule is for the D1/D3 bufferless edge rows. In D2, `rowid` is the hop id and hops 0/3 are SCMS hops with real FIFOs, so senders there needed no credit and could overflow them.
- **Why this fix:** gate the bypass with `!IS_*_IN_D2`, so D2 hops 0/3 use the same credited path that hops 4/7 already use with the same return logic. The cover is removed, with a one-line reason left in its place.
- **Scope:** D1/D3 unchanged (rows 0/3 there really are bufferless).

### #12c – D2 TA credits never came back (`crs_csb.sv`, `cms_tgr.sv`, `cms_ta.sv`)
- **Failure:** the D2 `COV_ta_credit_returned` stayed bounded. On analysis, every D2 TA starts with 2 credits per destination hop and never gets any back, so after two turns to a hop it is blocked for good. `ta_fwd_prog_safety` hides this, because a missing credit counts as a stall.
- **Root cause:**
  - the CSB keyed the TA return on `fixed_sb.src_row`, the agent's row, not the TA's hop. The credit went to hop 1 or 2, where the egress absorbed it as a stray egress credit;
  - the TGR keyed it on `fixed_sb.ta_row`, which is pinned to 1 for all D1/D3→D2 turns;
  - the D2 TA counted only CSB-sourced returns, so even a correctly addressed TGR return was ignored.
- **Why this fix:** `var_sb.hop_src` is the hop of the block that injected the message (the TA), and the ring carries it unchanged. The TGR captures the received `var_sb` before it overwrites `hop_src` with its own column. The D2 TA adds TGR returns matched on `src_crsid`. TGR and CSB returns share one credit-ring slot, so they cannot double-count.
- **Scope:** D2 only at the time (made unconditional in `crs_csb` by #13).

### #13 – D1 col0 TA credits never came back (`cms_ta.sv`, `crs_csb.sv`)
- **Failure:** found by analysis and confirmed with probe covers: per row the counter reached 0 and a message was blocked, but `COV_d1_ta_credit_recovered_row` was unreachable. `symb_msg_will_eventually_get_out_of_ta` could not hold.
- **Root cause:** the D1 TA's credit loop assumed a TGR at the destination. The real destinations are a CSB (row 2), whose returns (`src = CSB`) the TA ignored and which addressed them by `src_row`, and two bufferless CRS (rows 0/3), which never return credits.
- **Why this fix:**
  - count CSB returns for row 2;
  - key the CSB return on `hop_src` (the TA's row) in all domains;
  - for rows 0/3, freeze the counter and report credit always available, the same bypass the egresses already use for bufferless rows.
  
  No credit numbers change.
- **Scope:** gated to D1 col0 (`IS_CMS_IN_D1`, `MY_COLUMN == 0`). D2 already used `hop_src`. D1 col1 / D3 TAs carry no traffic. It also stops stray credits reaching the D1 bufferless rows 0/3.

### #15 – TGR colloc FIFO overflow at D1 col0 (`cms_tgr.sv`; superseded by #16)
- **Failure:** the D1 col0 row1 egress colloc-DN FIFO slot[1] check failed (`C0R1_egr_fifo_eve_out.fsdb`). At t=70 the TGR colloc-right FIFO (depth 4) was written while full, and messages X3, X4, Y1 and B were lost. B was the egress's own colloc message, so its colloc credit never returned and the egress slot never drained.
- **Root cause:** rows 0/2/3 can each hold 2 credits towards row 1, plus 1 own colloc credit: 7 messages for a 4-deep FIFO. The overflow was silent because the FIFO overflow asserts are commented out.
- **Why this fix:** same rule as #2, the depth must cover the credit budget. A first version added new parameters and re-enabled the overflow asserts; it was reverted on request and replaced by literals, which #16 then replaced.

### #16 – Per-instance TGR/TA depths and the undriven `fifo_full[MY_COLUMN]` (`cms_tgr.sv`, `mesh_top.sv`; MAJOR CHANGE)
- **Failure:** the TGR buffer-full covers (`COV_*_after_noncolloc_buffer_full`, `COV_*_after_colloc_buffer_full`) were hit in about 5 cycles. That is too few messages to fill any FIFO legally.
- **Root cause:**
  1. In the generate loop, the own column (`colid == MY_COLUMN`) builds only the two colloc FIFOs, which drive their own `fifo_colloc_*` signals. So `fifo_full[MY_COLUMN]`, `fifo_rd_data[MY_COLUMN]` and `fifo_almost_empty[MY_COLUMN]` were never driven. JasperGold treats an undriven net as a free input, so `(|fifo_full)` could be 1 in any cycle, and the cover was hit without any congestion.
  2. The depth was a per-domain guess inside `cms_tgr`, applied to every FIFO, instead of each instance's credit budget. The `TGR_BUFFER_DEPTH` value that `mesh_top` already passes was ignored.
  3. Per-column FIFOs were built for the ASF columns 2 and 4, which the routing assumptions (`ASM_dst_col_not_asf`, `ASM_ta_col_not_asf`) forbid as destinations. They were dead state.
  4. The D3 TA depth of 12 had no basis: one TGR with 4 credits feeds each TA FIFO.
- **Why this fix:**
  - Tie the own-column per-column signals to their idle values (`full=0`, `empty=1`, `almost_empty=0`, `rd_data=0`). This removes the free input, so the covers mean what they say.
  - Set each FIFO's depth to its worst-case credit budget per instance:

    | Instance | Depth | Derivation |
    |---|---|---|
    | D1 col0 | 8 | colloc 7; per-column = 3 rows × 2 + own 2 |
    | D1 col1, D3 | 2 | no vring, only own egress traffic |
    | D2 | 21 | 3 other SCMS × (2+2) + 4 SCRS × 2 + 1 own colloc credit per side. #15's 22 counted both own colloc credits in one FIFO |

    It uses the existing `TGR_BUFFER_DEPTH` parameter, as requested (no new parameters), and is computed from the credit parameters, so it follows them.
  - Skip ASF-column FIFOs: they can never be written, so removing them only removes state.
  - Set the D3 TA depth to `MAX_TA_CREDITS_PER_TGR` (4), the same as every other TA.
- **Not changed:**
  - Routing-unreachable per-column FIFOs (e.g. a D2 hop-3 TGR never sends to col 0) are kept. Removing them would hard-code the D2 routing map in `cms_tgr`.
  - There is no shared or cumulative depth: credits are per destination row, so all of them can land in one FIFO.
  - CSB, ASF and egress depths, the credit counters and the routing are untouched.
  - The overflow asserts stay commented out.
- **Expected:** the non-colloc full covers become deep or bounded instead of ~5 cycles. The colloc full covers need 8 (D1 col0) or 21 (D2) messages. If one still hits in a few cycles, that points to another undriven signal.

### Checker / environment rows (`env`)
- **Slot checks** (`dual_wr_fifo.sv`, `fifo.sv`): these are the per-message liveness checks that caught #4, #6, #7, #9 and #15. `ENABLE_SLOT_CHECKS` is enabled only where the FIFO can actually be written. D1 col1 and D3 egress per-dst FIFOs are never written, because all their traffic is colloc, so checks there would be vacuous.
- **Arbitration checks** (`vring_inter_queue_arbitration.sv`, `cms_top.sv`): egress-vs-TA fairness. They are enabled only at D1 col0 and D2, where both requesters can contend.
- **`gen_buf_full_cov`** (`cms_tgr.sv`): the TGR buffer-full covers exist only where the FIFOs can fill (D1 col0, D2). D1 col1 and D3 TGR FIFOs hold at most 1–2 messages.
