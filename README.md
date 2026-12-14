# Mesh FV – Change Table (file / line / before → after / property / reason)

Built from `FV_failure_debug_log.md` items #1–#16. Items #11–#16 come from the cover-debug chat sessions of 2026-12-02 onwards.
Line numbers were checked against the current code on 2026-12-03 (#16 on 2026-12-13). Path prefix `mesh_top.` is dropped in the Property column.
JasperGold re-runs are pending for every item.

The tables are split **by the domain where the failure was seen**. Shared modules (`mesh_ring`, `cms_tgr`, `cms_ta`, `crs_csb`, InjAS) are used in several domains, so the **Applies to** column shows every domain whose behaviour the change affects. Each row has the **root cause** and the **reason for the fix**. The section **[Failure and fix rationale, item by item](#failure-and-fix-rationale-item-by-item)** at the end gives the full story of each item.

### Domain map (for reading the tables)

| Domain | Columns | Nodes | Notes |
|---|---|---|---|
| **D1** | 0, 1 | col0 has a vring: row0 and row3 are bufferless CRS, row1 is the SCMS (egress/TA/TGR), row2 is a CRS with a CSB. col1 has only the row1 SCMS and no vring | D1 col0 ↔ D2 hop 7; D1 col1 ↔ D2 hop 0 (through the ASF in col 2) |
| **D2** | 3 | 8-hop full ring: SCMS at hops 0/3/4/7, SCRS (CSB) at hops 1/2/5/6 | `src_row` / `dst_row` are hop ids |
| **D3** | 5, 6 | row1 SCMS only, no vring | D3 col5 ↔ D2 hop 3; D3 col6 ↔ D2 hop 4 (through the ASF in col 4) |
| **ASF** | 2, 4 | one ASF per D1/D3 column on each hring | never a destination column |

---

## Domain 1 (D1) – design / model fixes

| # | File | Line(s) | Before → After | Failing property | Root cause | Why this fix | Applies to |
|---|------|---------|----------------|------------------|------------|--------------|------------|
| 1 | `mesh/sva/mesh_ring.sv` | 99–101 | **B:** `{(dir1[N-2:1] \| req_in[N-2:1]), 2'b0}`<br>**A:** `{(dir1[N-2:1] \| req_in[N-2:1]), req_in[0], 1'b0}` | D1 col0 row1 egress `egress_fwd_prog_safety_loc` (`D1_egresss.fsdb`) | The InjAS reserve-request shift carried only the interior hops. Row 0 (bufferless CRS, sink edge of the UP half-ring) grabbed the token, but its request at bit 0 was dropped. Nobody acked, so `flag_token_grabbed` stayed 1, the token was lost, and row 1 could never reserve a slot again | Put the edge request into the shift path like any other hop's request. InjAS itself is not changed | All `mesh_ring`s (D1 vring, D12/D32 hrings) |
| 1 | `mesh/sva/mesh_ring.sv` | 102–104 | **B:** `{(dir2[N-2:1] \| req_in[2N-2:N+1]), 2'b0}`<br>**A:** `… req_in[N], 1'b0}` | same | Same as above, DN half-ring (`req_in[N]` dropped) | Same | All `mesh_ring`s |
| 3 | `mesh/sva/mesh_ring.sv` | 100–101, 103–104 | **B:** no term for `req_in[N-1]` / `req_in[2N-1]`<br>**A:** `\| ({{(N-1){1'b0}}, req_in[N-1]} << (N-1))` (and `req_in[2N-1]`) | same egress `fwd_prog` (`Domain1_egr.fsdb`, after #1) | Row 0 grabbed the token for **DN** starvation, and in DN it is the **acking edge** itself. Its request bit (`req_in[2N-1]`) is outside the shift path and was dropped. The token vector went to all zeros at t=230 and never recovered | Loop the edge's request back to itself, so it acks its own request and the token is released after one bubble lap (~8 cycles). The existing ack mechanism is kept | All `mesh_ring`s |
| 8 | `cms/crs_csb.sv` | 211, 212, 294, 295 | **B:** `!(… && dst_rowid == i && (num_credits == acc[i]))`<br>**A:** `!(… && dst_rowid == i)` | D1 col0 row2 CSB `csb_fwd_prog_safety` (`D1_csb_r2.fsdb`) | A row could request a new credit return in the same cycle its previous return was being accepted. The new request read the old `acc`, which still held the credits being returned. The guard worked only if no new credit had arrived in between. The same credits were returned twice, `acc` underflowed to 127, the egresses were over-credited, and the CSB FIFO overflowed and overwrote the symbolic message | The request-block condition is now identical to the `acc` decrement condition, so a row is blocked exactly in the cycle its own return is subtracted. One term removed; a larger "owed credits" rewrite was reverted | All CSBs (D1, D2) |
| 8 | `cms/cms_tgr.sv` | 507, 508, 591, 592 | **B:** same term<br>**A:** removed | same pattern | Same double return in the TGR's egress/TA credit returns | Same | All TGRs |
| 8 | `cms/cms_ta.sv` | 364, 423 | **B:** `… && (num_credits == ta2tgr_credits_acc[i])`<br>**A:** removed | same pattern | Same double return in the TA's TA→TGR returns | Same | All TAs |
| 9 | `mesh/sva/asf.sv` | 19 | **A:** new `parameter EDGE_COL = 0` | D1 col1 row1 egress `egress_fifo_per_colloc_up_dst…gen_slot[0].AST_slot_msg_in_eventually_out`; `cms_tgr_inst.symb_msg_will_eventually_get_out_of_tgr` (`D1_R1_C1_EGR.fsdb`) | The ASF had no way to know which D1/D3 column it serves (see next row) | `mesh_top` knows the wiring, so it passes the column in | D1 and D3 ASFs |
| 9 | `mesh/sva/asf.sv` | 50–52 | **B:** `SRC_COLID_BIAS = RIGHT ? ((MY_COL==NUM_COLS_D1) ? 'd0 : MY_COL-1) : (MY_COL+1)` (DST likewise)<br>**A:** `IS_D12_ASF`; the D1/D3-side term uses `EDGE_COL` | same | The bias was written for the old topology, with one ASF serving all D1 columns. With one ASF per column, every D1–D2 ASF assumed it served col 0. The col1 ASF ignored col1 messages (`hop_src = 1`) and returned no ASF credits. The col1 TGR stayed at 0 ASF credits, so the egress colloc credit never came back and the egress FIFO was stuck | Only the D1/D3-side term changes. Col0 / col5 get the same value as before, so their behaviour is identical | D1 and D3 ASFs |
| 9 | `mesh/sva/mesh_top.sv` | 1285, 1313 | **A:** `.EDGE_COL (colid)` | same | D12 ASF `[colid]` sits on D1 column `colid` | Correct mapping from the hring wiring | D1 ASFs |
| 10 | `common/injection_anti_starvation.sv` | 40–41 | **A:** new `injas_starved`, `injas_progress = (any progress) && !injas_starved` | D1 col0 row1 TA `gen_ta_fwd_prog_sweep[118].ta_fwd_prog_safety` (`Dom1_ta_r1.fsdb`) | One starvation counter serves two requesters: vring injection and colloc into the own TGR. Every colloc grant reset the counter or blocked the token grab in that cycle. Formal lined the colloc grants up with each token arrival, so the TA's vring starvation (~1200 ns) was never acted on | Progress may reset the counter only when **no** requester is still starved. When nothing is starved, behaviour is unchanged | Every InjAS (vrings, hrings, credit rings) |
| 10 | `common/injection_anti_starvation.sv` | 47, 88, 98 | **B:** `(valid_out && ready_in) \|\| (colloc_tgr_req && colloc_tgr_gnt)`<br>**A:** `injas_progress` | same | Same | The counter reset, `reserve_req_out` and the token grab now all use the same rule | Every InjAS |
| 13 | `cms/cms_ta.sv` | 180 | **A:** `localparam bit D1_BUFLESS_DST = IS_CMS_IN_D1 && MY_COLUMN==0 && (rowid==0 \|\| rowid==3)` | D1 col0 TA `symb_msg_will_eventually_get_out_of_ta`; probe `COV_d1_ta_credit_recovered_row` unreachable | The D1 col0 TA's credit loop assumed a **TGR** at the destination row. The real destinations are rows 0/3 (bufferless CRS, which never return credits) and row 2 (a CSB). After 2 sends to a row the counter was 0 forever and the TA was blocked | Mark the bufferless rows (the same rows as the `crs_bufferless` instantiation) | D1 col0 TA |
| 13 | `cms/cms_ta.sv` | 185 | **B:** `else begin` (always counted)<br>**A:** `else if (!D1_BUFLESS_DST) begin` | same | With no returns, the 2-bit counter for rows 0/3 would wrap | Freeze the counter for rows 0/3 | D1 col0 TA |
| 13 | `cms/cms_ta.sv` | 191 | **B:** D1 counter added only `TGR2TA_credit_return_*`<br>**A:** `+ (IS_CMS_IN_D1 && CSB2TA_credit_return_*.valid && src_rowid == rowid) ? num_credits : 0` | same | Row 2 is a CSB, so its returns arrive with `src = CSB`. The D1 TA counted only `src = TGR`, so every row-2 credit was dropped | Count the returns that actually arrive | D1 TAs |
| 13 | `cms/cms_ta.sv` | 197 | **B:** `TGR2TA_credit_avail = (counter != 0 && …)`<br>**A:** `= D1_BUFLESS_DST \|\| (…)` | same | Rows 0/3 never return credits, but they always sink | Same bypass the egresses already use for these rows | D1 col0 TA |
| 13 | `cms/crs_csb.sv` | 142–145 | **B:** `IS_CRS_IN_D2 ? var_sb.hop_src : fixed_sb.src_row` (after #12c)<br>**A:** `var_sb.hop_src` in all domains | same | The row-2 CSB addressed the TA credit return by `src_row` (the D2 source hop), not the TA's row. The return went to row 0/3 (a stray egress credit) or nowhere | `hop_src` holds the row of the TA that injected the message, and the ring carries it unchanged | All CSBs (no-op in D2) |
| 15 | `cms/cms_tgr.sv` | 73 | **B:** `TGR_BUFFER_DEPTH_EFF = IS_CMS_IN_D2 ? 12 : 4`<br>**A:** `= IS_CMS_IN_D2 ? 22 : ((IS_CMS_IN_D1 && MY_COLUMN==0) ? 8 : 4)` | D1 col0 row1 egress `egress_fifo_per_colloc_dn_dst…gen_slot[1].AST_slot_msg_in_eventually_out` (`C0R1_egr_fifo_eve_out.fsdb`) | The TGR colloc-right FIFO was 4 deep, but rows 0/2/3 (2 credits each) + own colloc 1 = 7 messages can target it. At t=70 a write while full dropped 4 messages, including the egress's own colloc message, so its credit never returned. The overflow was silent because the overflow asserts are commented out | The depth must cover the credit budget. **Superseded by #16** (localparam removed) | – (removed) |
| 16 | `mesh/sva/mesh_top.sv` | 617–619 | **B:** TGR depth (ignored by `cms_tgr`)<br>**A:** `(colid == 0) ? ((NUM_ROWS-1)*MAX_CSB_CREDITS_PER_EGRESS + MAX_TGR_CREDITS_PER_EGRESS) : MAX_TGR_CREDITS_PER_EGRESS` = 8 / 2 | TGR buffer-full covers hit in ~5 cycles | The depth was a per-domain guess inside `cms_tgr` (see the common #16 rows). D1 col0: colloc needs 7, and the per-column FIFO (to col 3) needs 3 rows × 2 + own 2 = 8. D1 col1 has no vring, so only its own egress (2) | Per-instance worst case, computed from the credit parameters, using the existing parameter | D1 TGRs |

## Domain 2 (D2) – design / model fixes

| # | File | Line(s) | Before → After | Failing property | Root cause | Why this fix | Applies to |
|---|------|---------|----------------|------------------|------------|--------------|------------|
| 2 | `mesh/sva/mesh_top.sv` | 2614–2620 | **A:** `D2_NUM_SCRS_HOPS`, `D2_NUM_SCMS_HOPS`, `D2_CSB_BUFFER_DEPTH` (= 24) from the credit budget | D2 SCRS hop1 `crs_sb_inst.csb_fwd_prog_safety` (`D2_csb_failure_safety.fsdb`) | The CSB never back-pressures, and credits are not split per left/right side. One side can receive 4 SCMS × (egress 2 + TA 2) + 3 SCRS × 2 + own colloc 2 = **24** messages, but the depth was hard-coded to **12**. At t=140 the left FIFO was full, a dual write overwrote the slot holding the symbolic message, and the pointers wrapped | The depth must cover the credit budget. It is computed from the credit parameters, so it follows them. Lowering the credits was rejected because it changes traffic | D2 CSBs (hops 1/2/5/6) |
| 2 | `mesh/sva/mesh_top.sv` | 2635 | **B:** D2 `crs_top` used the default depth<br>**A:** `.CSB_BUFFER_DEPTH (D2_CSB_BUFFER_DEPTH)` | same | Same | Pass the computed depth | D2 CSBs |
| 2 | `cms/crs_csb.sv` | 54 | **B:** `CSB_BUFFER_DEPTH_EFF = IS_CRS_IN_D2 ? 12 : CSB_BUFFER_DEPTH`<br>**A:** `= CSB_BUFFER_DEPTH` | same | The hard-coded 12 overrode the parameter | Single source for the depth | All CSBs (D1 unchanged) |
| 4 | `cms/crs_csb.sv` | 244, 327 | **B:** `{2{\|req}} && {ae_req, ta_req}`<br>**A:** `{2{\|req}} & {ae_req, ta_req}` | D2 hop0 egress FIFO[1] `gen_slot[0].AST_slot_msg_in_eventually_out` (`D2_slot_msg_eve_out.fsdb`) | Logical `&&` gives a 1-bit result, which is widened to `2'b01`. Every credit return was sent to the **TA** slot with `num_credits = 0`, so the hop-0 egress counter stayed at 0 and its FIFO never drained | `&` is the intended bitwise mask | All CSBs |
| 4 | `cms/crs_csb.sv` | 179, 189 | **B:** `.dst == CRS_EGRESS`<br>**A:** `.dst != TA` | same | The accumulator decrement matched only SCRS egresses. Returns to SCMS hops (`CMS_EGRESS`) were never subtracted and would be re-sent forever | `dst != TA` covers both egress types with one compare | All CSBs |
| 4 | `cms/cms_tgr.sv` | 540, 624 | **B:** `&&`<br>**A:** `&` | same | Same `&&` bug in the TGR | Same | All TGRs (D1 too) |
| 4 | `cms/cms_tgr.sv` | 472, 482 | **B:** `.dst == CMS_EGRESS`<br>**A:** `.dst != TA` | same | Returns to SCRS hops (`CRS_EGRESS`) were never subtracted | Same | All TGRs |
| 5 | `cms/cms_ta.sv` | 130, 171 | **A:** new `fifo_rd_data_next`, connected to `.rd_data_next` | D2 hop0 TA `ta_fwd_prog_safety` (`D2_ta_failure.fsdb`) | See next row | Uses the existing `dual_wr_fifo` port | All TAs |
| 5 | `cms/cms_ta.sv` | 296, 311 | **B:** `dn/up_msg_out <= fifo_rd_data[i]`<br>**A:** `<= fifo_rd_data_next[i]` | same | When the ring accepted A (pop) and the FIFO was granted again in the same cycle, the output register copied the head **before** the pop, i.e. A again. A was sent twice and the symbolic message behind it was popped without being sent | `rd_data_next` is the head after this cycle's pop: the same as `rd_data` when there is no pop. `crs_egress` already does this | All TAs |
| 6, 7 | `cms/crs_top.sv` | 286 | **B:** `vring_up_ready_out = csb_up_ready_out`<br>**A:** `= csb_up_ready_out && up_colloc_csb_gnt[0]` | D2 hop0 egress FIFO[5] `gen_slot[1].AST_slot_msg_in_eventually_out` (`D2_egr_idx5.fsdb`) | A message passing an SCRS (hop 6) arrived in the same cycle the SCRS's own egress won the CSB mux. The CSB accepted the **egress** message, and that ready was sent straight back to the ring, which treated the passing message as consumed. The message was dropped and its credit never returned | Ack the ring only when the ring input won the mux (`gnt[0]`). This mirrors the egress side, which already uses `gnt[1]` | D2 SCRS and D1 col0 row2 CRS |
| 6, 7 | `cms/crs_top.sv` | 387 | **B:** `vring_dn_ready_out = csb_dn_ready_out`<br>**A:** `= csb_dn_ready_out && dn_colloc_csb_gnt[0]` | D2 hop0 egress FIFO[4] (`D2_egr_idx4.fsdb`) | Same, DN direction (dropped at hops 1/2) | Same | Same |
| 12b | `cms/cms_egress.sv` | 269, 336, 340 | **B:** `(rowid == 0) \|\| (rowid == 3)` (credit freeze / bypass)<br>**A:** `!IS_CMS_IN_D2 && (…)` | `cms_tgr_inst.gen_buf_full_cov.COV_tgr_all_buffers_congested` (D2 hops 0/3) | The "rows 0/3 are bufferless, skip credits" rule is for D1/D3 edge rows. It was also applied in D2, where `rowid` is the hop id and hops 0/3 are SCMS hops with real FIFOs. Every D2 egress could send to hops 0/3 without credits and overflow their TGR FIFOs | Gate the bypass to D1/D3. D2 hops 0/3 now use the same credited path as hops 4/7, with the same return logic | D2 SCMS egresses |
| 12b | `cms/crs_egress.sv` | 239, 316, 320 | **B:** same<br>**A:** `!IS_CRS_IN_D2 && (…)` | same | Same, for SCRS egresses | Same | D2 SCRS egresses |
| 12c | `cms/crs_csb.sv` | 142–145 | **B:** `CSB2TA_credit_return` keyed on `fixed_sb.src_row`<br>**A:** keyed on `var_sb.hop_src` (unconditional since #13) | D2 `cms_ta_inst.gen_ta_credit_cov.gen_d2_credit.COV_ta_credit_returned` | `src_row` is the original agent's row, not the hop of the TA that turned the message. The credit went to hop 1/2, where the egress absorbed it as a stray egress credit. D2 TAs never got credits back and were blocked after 2 turns per hop | `hop_src` is written by the TA when it injects and carried unchanged by the ring | D2 CSBs (and D1 via #13) |
| 12c | `cms/cms_tgr.sv` | 390–391, 397–398, 403, 415 | **A:** `right_in_var_sb` / `left_in_var_sb`: the received `var_sb`, captured before `hop_src` is overwritten | same | The TGR overwrites `hop_src` with its own column on output, so the TA's hop was lost | Keep the TA's `hop_src` for the credit return | All TGRs |
| 12c | `cms/cms_tgr.sv` | 436–437 | **B:** `TGR2TA_credit_return` keyed on `fixed_sb.ta_row`<br>**A:** `IS_CMS_IN_D2 ? *_in_var_sb.hop_src : fixed_sb.ta_row` | same | `ta_row` is pinned to 1 for every D1/D3→D2 turn, so the return went to the wrong hop | Use the TA's hop | D2 TGRs |
| 12c | `cms/cms_ta.sv` | 213–215 | **B:** D2 counter added only `CSB2TA_credit_return_*`<br>**A:** also adds `TGR2TA_credit_return_*` (matched on `src_crsid`) | same | The D2 TA ignored TGR-sourced returns (destination at SCMS hops 0/3/4), even when they were correctly addressed | Count both return types. They share one credit-ring slot, so they cannot double-count | D2 TAs |
| 16 | `mesh/sva/mesh_top.sv` | 1034–1035, 2025–2026 | **B:** TGR depth (ignored by `cms_tgr`)<br>**A:** D2 expression = **21** | TGR buffer-full covers hit in ~5 cycles | #15 used 22, counting both own colloc credits in one FIFO. The up credit goes to colloc-left and the dn credit to colloc-right | 3 other SCMS × (egress 2 + TA 2) + 4 SCRS × 2 + 1 own colloc = 21 (per-column worst case 16) | D2 TGRs (hops 0/3/4/7) |

## Domain 3 (D3) – design / model fixes

| # | File | Line(s) | Before → After | Failing property | Root cause | Why this fix | Applies to |
|---|------|---------|----------------|------------------|------------|--------------|------------|
| 9 | `mesh/sva/asf.sv` | 19, 50–52 | see the D1 #9 rows (shared change) | D3 col6 row1 egress colloc slot check (bounded) | Both D3–D2 ASFs used `MY_COL+1 = 5`, so both assumed they served col 5. The col6 ASF never returned ASF credits to the col6 TGR, so it was stuck in the same way as D1 col1 | The D3-side bias now comes from `EDGE_COL` | D3 ASFs |
| 9 | `mesh/sva/mesh_top.sv` | 2270, 2298 | **A:** `.EDGE_COL (NUM_COLS_D1+2+(NUM_COLS_D32-1-colid))` | same | `D32_HRING[colid]` holds the D3 SCMS of column `NUM_COLS_D1+2+(NUM_COLS_D32-1-colid)`, so ASF `[0]` serves col 6 and `[1]` serves col 5 | Correct mapping from the hring wiring. Col5 keeps its old value | D3 ASFs |
| 16 | `mesh/sva/mesh_top.sv` | 1840–1842 | **B:** TGR depth (ignored by `cms_tgr`); `.TA_BUFFER_DEPTH (NUM_COLS_D32*MAX_TA_CREDITS_PER_TGR)` = 12<br>**A:** `.TGR_BUFFER_DEPTH (MAX_TGR_CREDITS_PER_EGRESS)` = 2; `.TA_BUFFER_DEPTH (MAX_TA_CREDITS_PER_TGR)` = 4 | TGR buffer-full covers hit in ~5 cycles | D3 has no vring, so its TGR only sees its own egress (1 up + 1 dn colloc credit). The TA depth of 12 had no basis: one TGR with 4 credits feeds each TA FIFO | Size to the worst case; the TA depth now matches every other TA | D3 TGRs and TAs |

## Common (all domains) – design / model fixes

#16: the TGR FIFO structure in `cms/cms_tgr.sv`. The failure was seen as TGR buffer-full covers (`COV_*_after_noncolloc_buffer_full`, `COV_*_after_colloc_buffer_full`) being hit in ~5 cycles at D1 col0 and D2, which is too few messages to fill any FIFO legally.

| # | File | Line(s) | Before → After | Root cause | Why this fix | Applies to |
|---|------|---------|----------------|------------|--------------|------------|
| 16 | `cms/cms_tgr.sv` | 236–240 | **B:** `fifo_full/rd_data/almost_empty[MY_COLUMN]` undriven<br>**A:** tied to `0 / '0 / 0`, `fifo_empty = 1` in the own-column (`else`) branch | **Main root cause of the ~5-cycle covers.** For `colid == MY_COLUMN` the generate built only the two colloc FIFOs, which drive their own `fifo_colloc_*` signals. Bit `MY_COLUMN` of `fifo_full` was never driven, so JasperGold treated it as a **free input**, and `(\|fifo_full)` could be 1 in any cycle | Drive the bits with their idle values, so the covers reflect real congestion | All TGRs |
| 16 | `cms/cms_tgr.sv` | ~115 (old) | **B:** `assign fifo_empty[MY_COLUMN] = 1'b1;`<br>**A:** removed (moved into the generate) | Only one of the four own-column signals was tied off | Avoid a double driver with the new tie-offs | All TGRs |
| 16 | `cms/cms_tgr.sv` | 212–213 | **B:** `if (colid != MY_COLUMN)`<br>**A:** `if ((colid != MY_COLUMN) && (colid != NUM_COLS_D1) && (colid != (NUM_COLS_D1+NUM_COLS_D2+1)))` | Per-column FIFOs were built for the ASF columns 2 and 4, which `ASM_dst_col_not_asf` / `ASM_ta_col_not_asf` forbid as destinations. They were never written: dead state | Do not build them; less formal state | All TGRs |
| 16 | `cms/cms_tgr.sv` | 229–234 | **A:** `else if (colid != MY_COLUMN)`: tie `fifo_rd_data/full/empty/almost_empty` | The ASF-column slots are still read by the arbiters and covers | They must be driven, so no new free inputs appear | All TGRs |
| 16 | `cms/cms_tgr.sv` | ~73 (old) | **B:** `localparam TGR_BUFFER_DEPTH_EFF = …`<br>**A:** removed | The depth was a per-domain guess applied to every FIFO, and it ignored the `TGR_BUFFER_DEPTH` value that `mesh_top` already passes | Size each instance from `mesh_top` (see the D1/D2/D3 #16 rows). No new parameters | All TGRs |
| 16 | `cms/cms_tgr.sv` | 216, 244, 259 | **B:** `.DEPTH (TGR_BUFFER_DEPTH_EFF)`<br>**A:** `.DEPTH (TGR_BUFFER_DEPTH)` | Same | Per-instance credit budget | All TGRs |

---

## Common (all domains) – checker / cover changes

| # | File | Line(s) | Before → After | Property | Root cause | Why this fix | Applies to |
|---|------|---------|----------------|----------|------------|--------------|------------|
| env | `cms/dual_wr_fifo.sv` | 4, 103–107 | **A:** `parameter ENABLE_SLOT_CHECKS = 0`; per-slot `AST_slot_msg_in_eventually_out` | new check | No check existed that a message written into a FIFO slot eventually leaves it | Per-message liveness inside each FIFO. This check caught #4, #6, #7, #9 and #15 | All dual-write FIFOs |
| env | `mesh/sva/fifo.sv` | 4, 81–84 | **A:** same | new check | Same | Same, for single-write FIFOs | All single-write FIFOs |
| env | `cms/cms_egress.sv` | 231, 247 | **A:** `.ENABLE_SLOT_CHECKS (1)` | egress colloc slot checks | – | Colloc FIFOs are used in every domain | All egresses |
| env | `cms/cms_egress.sv` | 214 | **A:** `.ENABLE_SLOT_CHECKS (IS_CMS_IN_D2 \|\| (IS_CMS_IN_D1 && MY_COLUMN == 0))` | egress per-dst slot checks (vacuous) | D1 col1 and D3 send everything to their own row 1 (colloc), so these FIFOs are never written | Avoid 18 vacuous checks | D1 col0, D2 |
| env | `common/vring_inter_queue_arbitration.sv` | 4, 102–120 | **A:** `parameter ENABLE_CHECKS = 1`; `gen_arb_chk` with `AST_ta/egr_req_with_credit_and_prio_gets_gnt`, `AST_ta/egr_loser_gets_gnt_next` | new egress-vs-TA arbitration checks | No fairness check between the egress and the TA | Arbitration fairness | All vrings |
| env | `cms/cms_top.sv` | 449, 619 | **A:** `.ENABLE_CHECKS ((IS_CMS_IN_D1 && MY_COLUMN==0) \|\| IS_CMS_IN_D2)` | same (vacuous elsewhere) | The D1 col1 / D3 egress never injects non-colloc traffic, so there is no contention | Keep the checks only where they can fire | D1 col0, D2 |
| env | `cms/cms_tgr.sv` | 772 | **B:** covers always instantiated<br>**A:** `generate if (IS_CMS_IN_D2 \|\| (IS_CMS_IN_D1 && MY_COLUMN==0)) begin : gen_buf_full_cov` | `COV_*_valid_out_after_*_buffer_full` failing at D1 col1 / D3 col6 | Those TGR FIFOs hold at most 1–2 messages (colloc credits only) | Covers can never be hit there | D1 col0, D2 |
| 11 | `cms/cms_ta.sv` | 559–561 | **B:** `COV_symb_msg_entered_ta: symb_msg_in && (… accept of symb …)`<br>**A:** `symb_msg_in &&` removed | `COV_symb_msg_entered_ta` bounded 20–24 | `symb_msg_in` goes high the cycle **after** the accept. Requiring it together with the accept means a second copy of the symbolic message, which the environment forbids. The tool cannot prove this, so the cover stays bounded | The cover now witnesses the arrival itself | All TAs |
| 11 | `cms/cms_ta.sv` | 582, 584, 587, 589 | **B:** `COV_symb_presented[_tagged]_left/right: symb_msg_in && …`<br>**A:** `symb_msg_in &&` removed | `COV_symb_presented_*` bounded 20–51 | Same impossible gate | Same | All TAs |
| 11b | `cms/cms_ta.sv` | 583, 588 | **B:** `COV_left/right_nexthop_*ta: symb_msg_in && valid && next_hop == *_TA`<br>**A:** `valid && next_hop == *_TA` | `COV_left/right_nexthop_*` bounded 36–60 | The gate turned a tagging check into a contention scenario and duplicated `COV_ta_*_presented` | Check exactly what the cover's comment says | All TAs |
| 12a | `cms/cms_ta.sv` | 581, 586 | **B:** tagged covers on both sides (`MY_COLUMN != 0` guard)<br>**A:** `if (ASF_ON_RIGHT) gen_left_tagged_covs else gen_right_tagged_covs` | tagged covers bounded at D2 hops 0/7 (left) and 3/4 (right) | Column 3 hosts TAs that accept on different sides, so a column guard cannot be correct. The wrong tag can never arrive at that TA, so these covers were illegal | `ASF_ON_RIGHT` selects the accepting side for all 5 TAs | All TAs |
| 14 | `cms/cms_ta.sv` | 544–548 | **B:** `COV_ta_left/right_presented` on both ports (`symb_msg_in` gate)<br>**A:** `if (ASF_ON_RIGHT) gen_left_presented_cov else gen_right_presented_cov`; no gate | `COV_ta_right_presented` (D1 col0) unreachable; `COV_ta_left/right_presented` (D2) bounded 42–90 | On the folded hring a turned message arrives **only** on the TA port facing away from the ASF. The other port only sees the node's own U-turned output. #12a had misread the ring slot order (the first element of `{…}` is slot 5) | Keep only the accepting-port covers | All TAs |
| 14 | `cms/cms_ta.sv` | 582, 587 | **B:** `COV_symb_presented_left/right` on both ports<br>**A:** moved into `gen_left/right_tagged_covs` | `COV_symb_presented_*` (non-accepting port) bounded / unreachable | Same | Same | All TAs |

## Domain 1 (D1) – checker / cover changes

| # | File | Line(s) | Before → After | Property | Root cause | Why this fix |
|---|------|---------|----------------|----------|------------|--------------|
| 13 | `cms/cms_ta.sv` | 612 | **B:** D1 `COV_ta_credit_returned` commented out<br>**A:** re-enabled; fires on TGR or CSB returns | – | It could never be hit, because the D1 TA never counted a return (#13) | Reachable after the #13 fix |
| 13 | `cms/cms_ta.sv` | 620–627 | **A:** probes `COV_d1_ta_csb_return_dropped`, `gen_d1_credit_probe[r].COV_d1_ta_credit_exhausted_row / _blocked_row / _recovered_row` (rows 0/3 skipped) | evidence for #13 | – | Proved that the D1 col0 TA lost its credits permanently: `recovered_row` unreachable, `blocked_row` covered |
| 14 | `cms/cms_ta.sv` | 622 | **B:** `COV_d1_ta_any_tgr_return` active<br>**A:** commented out with reason | `COV_d1_ta_any_tgr_return` proven unreachable | No D1 col0 destination row (0/2/3) has a TGR, so a TGR-sourced return can never exist | Remove a cover that is unreachable by construction |

## Domain 2 (D2) – checker / cover changes

| # | File | Line(s) | Before → After | Property | Root cause | Why this fix |
|---|------|---------|----------------|----------|------------|--------------|
| 12b | `cms/cms_tgr.sv` | 795 | **B:** `COV_tgr_all_buffers_congested`<br>**A:** removed (one-line comment with reason) | `COV_tgr_all_buffers_congested` bounded ×5 | Three full FIFOs need more messages than the credit budget allows (D2: 36 needed, 22 possible; D1 col0: 12 needed, 8 possible). It looked reachable at D2 hops 0/3 only because of the #12b credit-bypass bug | Unreachable once the bug is fixed |
| 12c | `cms/cms_ta.sv` | 634 | **B:** D2 `COV_ta_credit_returned` counted CSB returns only<br>**A:** also counts `TGR2TA_credit_return_*` | `COV_ta_credit_returned` (D2) bounded | Same gap as the #12c counter: TGR returns were ignored | Matches the #12c counter fix |

## Domain 3 (D3) – checker / cover changes

None specific to D3. The D3 TGR buffer-full covers are not instantiated (see `gen_buf_full_cov` above), and the TA cover changes in the common table also apply to D3.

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
