# Mesh FV – Change Table (file / line / before → after / property / reason)

Built from `FV_failure_debug_log.md` items #1–#15. Items #11–#15 come from the cover-debug chat session of 2026-12-02.
Line numbers were checked against the current code on 2026-12-03. Path prefix `mesh_top.` is dropped in the Property column.
JasperGold re-runs are pending for every item.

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
| 15 | `cms/cms_tgr.sv` | 73 | `TGR_BUFFER_DEPTH_EFF = IS_CMS_IN_D2 ? 12 : 4` | `= IS_CMS_IN_D2 ? 22 : ((IS_CMS_IN_D1 && MY_COLUMN==0) ? 8 : 4)` | `D1_SCMS_COL[0].D1_SCMS_ROW[1]…egress_fifo_per_colloc_dn_dst.gen_slot_chk.gen_slot[1].AST_slot_msg_in_eventually_out` (`C0R1_egr_fifo_eve_out.fsdb`) | The TGR colloc FIFO (4) was smaller than its credit budget (7), so it overflowed and the egress's message was lost. D2 budget is 22, D1 col0 is 8 |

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
| 8 | "Owed credits" rewrite (`*_owed`, `cap_credits`, `AST_*_no_credit_over_return_*`) in `crs_csb` / `cms_tgr` / `cms_ta` | Too much logic change; replaced by the one-term fix above |
| 15 | New `MAX_*_CREDITS` parameters in `cms_tgr` / `cms_top`; FIFO overflow asserts re-enabled in `dual_wr_fifo` / `fifo` | Replaced by literal depths; the overflow asserts stay commented out as requested |
