# Mesh FV – Fix Summary, One Paragraph per Item (#1–#19)

One short paragraph per item: what went wrong and how it was fixed. The full details are in `FV_failure_debug_log.md`, and the file/line tables are in `FV_change_table.md`.

**#1 – InjAS request lost at the sink edge (`mesh_ring.sv`).** On a full ring, a node that cannot inject grabs the anti-starvation (InjAS) token and sends a reserve request around the ring. The shift logic only passed on requests from middle hops, so a request from the sink-edge hop (bit 0 of each half) was dropped. Nobody acknowledged it, the token was never released, and the D1 col0 egress starved. Fix: feed `req_in[0]` / `req_in[N]` into the shift register like every other hop's request.

**#2 – D2 CSB FIFO too small (`mesh_top.sv`, `crs_csb.sv`).** The CSB never pushes back on senders, so its depth must hold every credit that can target it. One side can receive 24 messages, but the depth was hard-coded to 12. The FIFO overflowed and overwrote the symbolic message. Fix: remove the hard-coded 12 and compute `D2_CSB_BUFFER_DEPTH` (= 24) in `mesh_top` from the credit parameters.

**#3 – InjAS request lost at the acking edge (`mesh_ring.sv`).** This is the opposite case to #1. When the acking-edge hop itself grabbed the token, its request bit was outside the shift path and was dropped, so the token was lost again. Fix: loop the acking edge's own request back to itself, so it acknowledges its own request and releases the token after one bubble lap.

**#4 – Credit returns sent to the wrong place (`crs_csb.sv`, `cms_tgr.sv`).** The return-select used the logical `&&` instead of `&`. That produced a 1-bit result, widened to `2'b01`, so every return went to the TA with 0 credits and egresses never got their credits back. Also, the accumulator decrement matched only one egress type, so returns to the other type would never be subtracted. Fix: use `&`, and match `dst != TA`.

**#5 – TA sent a message twice and lost the next one (`cms_ta.sv`).** When the FIFO head was popped and the FIFO was granted again in the same cycle, the TA output register captured the old head. One message was sent twice and the symbolic message behind it was dropped. Fix: capture `rd_data_next` (the head after this cycle's pop), as `crs_egress` already does.

**#6 / #7 – SCRS acknowledged a message that was only passing by (`crs_top.sv`).** If the local egress won the CSB mux in the same cycle a message was passing on the ring, the CSB's ready was passed straight back to the ring. The passing message was treated as consumed and lost, which hit FIFO[4] (DN) and FIFO[5] (UP). Fix: acknowledge the ring only when the ring input actually won the mux (`&& colloc_csb_gnt[0]`).

**#8 – Credits returned twice (`crs_csb.sv`, `cms_tgr.sv`, `cms_ta.sv`).** A row could request a new return in the same cycle its previous return was being accepted. The new packet read the accumulator before the old return had been subtracted, so the same credits were returned twice whenever the guard `num_credits == acc[i]` didn't match exactly. The accumulator then wrapped to 127, the egresses were over-credited, and the CSB FIFO overflowed. Fix: drop the `num_credits == acc[i]` term, so a row is always blocked in the cycle its own return is accepted.

**#9 – ASF assumed the wrong column (`asf.sv`, `mesh_top.sv`).** Each ASF worked out which D1/D3 column it serves from its own position, which was correct only for the old topology. Every D1–D2 ASF therefore assumed col 0 and every D3–D2 ASF col 5, so D1 col1 and D3 col6 never got ASF credits back and their TGR/egress stalled. Fix: a new `EDGE_COL` parameter, passed from `mesh_top` to each ASF.

**#10 – Collocated traffic hid vertical-ring starvation (`injection_anti_starvation.sv`).** One starvation counter served both the vertical ring and the collocated path. Any collocated grant reset it, so the TA's starvation on the vertical ring was never acted on. Fix: reset the counter or allow the token grab only when no requester is still starved (`injas_progress = progress && !injas_starved`).

**#11 / #11b – Covers that could never be hit because of a `symb_msg_in` gate (`cms_ta.sv`).** These covers required `symb_msg_in` together with the symbolic message arriving, which needs a second copy of a message that is unique in the mesh. They stayed bounded forever. Fix: remove the gate so each cover checks the arrival or tagging event its comment describes.

**#12a / #14 – TA covers on the wrong port (`cms_ta.sv`).** On the folded horizontal ring, turned traffic arrives only on the TA port facing away from the ASF. The other port only sees the node's own U-turned traffic. Covers on that other port could never be hit (#12a also had the ring direction backwards). Fix: generate the "presented" and tagged covers only on the accepting side, selected by `ASF_ON_RIGHT`. `COV_d1_ta_any_tgr_return` (proven unreachable) was commented out.

**#12b – D2 egress skipped credits for hops 0/3 (`cms_egress.sv`, `crs_egress.sv`, `cms_tgr.sv`).** The rule "rows 0/3 are bufferless, so no credit is needed" belongs to D1/D3. It was also applied in D2, where hops 0/3 are SCMS nodes with real FIFOs, so senders could overflow them. Fix: limit that rule to D1/D3 (`!IS_*_IN_D2`). `COV_tgr_all_buffers_congested` was removed, because filling three FIFOs at once needs more messages than the credits allow.

**#12c – D2 TA credits never came back (`crs_csb.sv`, `cms_tgr.sv`, `cms_ta.sv`).** Credit returns to a D2 TA were addressed by `src_row` (CSB) or `ta_row` (TGR), and neither is the TA's hop. On top of that, the D2 TA ignored returns coming from a TGR. Each D2 TA was blocked for good after 2 messages per hop. Fix: address the return by `var_sb.hop_src` (the TGR captures it before overwriting it), and have the D2 TA count TGR returns too.

**#13 – D1 col0 TA credits never came back (`cms_ta.sv`, `crs_csb.sv`).** The TA expected a TGR at each destination row, but it sends to two bufferless CRS (rows 0 and 3, which never return credits) and one CSB (row 2). The CSB's returns were sent to the wrong row (`src_row`), and the ones that arrived were ignored (`src = CSB`). After 2 messages per row the TA was blocked for good. Fix:
- rows 0/3 always have a credit, and their counter is frozen;
- the TA counter adds CSB returns for row 2;
- `crs_csb` addresses the return by `hop_src` in every domain.

**#15 – TGR collocated FIFO overflow at D1 col0 (`cms_tgr.sv`; replaced by #16).** The collocated FIFO was 4 deep, but up to 7 credited messages can target it. The overflow dropped the egress's own collocated message, so its credit never returned and the egress slot check failed. Fix: a larger fixed depth, later replaced by #16.

**#16 – Per-instance TGR/TA depths and an undriven bit (`cms_tgr.sv`, `mesh_top.sv`; major change).** The main problem: `fifo_full[MY_COLUMN]` was never driven. JasperGold treated it as a free input, so the per-column buffer-full covers were hit after ~5 cycles without any real congestion. The other problems:
- the TGR depth was a per-domain guess that ignored the `TGR_BUFFER_DEPTH` value from `mesh_top`;
- FIFOs were built for the ASF columns, which can never be written;
- the D3 TA depth (12) had no basis.

Fix:
- tie off the own-column and ASF-column per-column signals, and don't build FIFOs for the ASF columns;
- compute `TGR_BUFFER_DEPTH` per instance in `mesh_top` from the credit parameters: D1 col0 = 8, D1 col1 / D3 = 2, D2 = 21;
- set the D3 TA depth to 4.

**#17 – TGR buffer-full covers still bounded (analysis only, no code change).** 11 of the 19 bounded covers can never be hit. All of a TGR's FIFOs share one depth (the larger of the collocated and per-column needs), so the smaller kind can never fill:
- D1 col0 collocated: 7 < 8;
- D1 col0 left per-column: needs 8 + 1 > 8;
- D2 per-column: 16 < 21.

The other 8 (D2 collocated) can be hit in principle, but only when all 21 credits sit in one FIFO, which is far deeper than the bound reached. All 19 show as bounded because the tool can't prove the cross-module credit invariant.

**#18a–#18e – FIFO maps and depth table (analysis only, no code change).** For every TGR, CSB, TA and egress: how many FIFOs it has, how deep they are, what they hold and which are never written.
- TGR: 4 FIFOs (collocated left/right + 2 per-column). 8 per-column FIFOs are dead, because routing never sends to that column from that node.
- CSB: 2 FIFOs (one per local agent), depth = the whole credit pool (D1 10, D2 24). None dead.
- TA: one FIFO per destination row, depth 4. The whole TA is idle at D1 col1, D3 col5 and D3 col6 (9 dead FIFOs).
- Egress: depth 2, limited by the agent `ready` assumptions, not by credits. The per-row FIFOs at D1 col1, D3 col5 and D3 col6 are never written (9 dead FIFOs).

The only real depth mismatch is in the TGR: one depth serves two FIFO kinds whose credit pools differ (D1 col0: collocated 7 vs per-column 8; D2: collocated 21 vs per-column 16).

**#18f – Separate TGR collocated depth (`cms_tgr.sv`, `cms_top.sv`, `mesh_top.sv`).** Because the collocated and per-column FIFOs shared `TGR_BUFFER_DEPTH`, the kind with the smaller credit pool could never fill. Fix: a new parameter `TGR_COLLOC_BUFFER_DEPTH` (default = `TGR_BUFFER_DEPTH`) for the two collocated FIFOs, set per instance in `mesh_top`:
- D1 col0: collocated 7, per-column 8;
- D2: collocated 21, per-column 16;
- D1 col1 / D3: 2 / 2.

This makes the 8 D2 per-column buffer-full covers reachable (deep). The 2 D1 col0 collocated covers were expected to become reachable too, but #19 shows they are not.

**#18g – D1 col0 left per-column cover removed (`cms_tgr.sv`).** At col0 the left output can only come from the collocated-left FIFO. The cover therefore needs FIFO[3] full (8) plus one collocated message leaving = 9 messages, but the whole credit pool is 8. It can never be hit, whatever the depth. Fix: generate `COV_left_valid_out_after_noncolloc_buffer_full` only in D2 (`gen_left_noncolloc_cov`).

**#19 – D1 col0 collocated buffer-full covers still not hit with depth 7 (analysis only, no code change).** The FIFO drains while it fills.
- The output never stalls at col0: the ring slots next to col0 are always free, so `right_ready_in` and `left_ready_in` are always 1, and the FIFO pops 1 message per cycle.
- At most 2 messages enter per cycle (up + dn ports), and only for about 3 cycles, because one port has just 2–3 messages to bring.
- So the FIFO peaks at 6 (right; FIFO[3] can steal one drain cycle) or 5 (left; single-client arbiter) and never reaches 7.

Depth 7 is kept, because 7 credits can still be outstanding. Option (not applied): restrict both covers at D1 col0, or add helper covers or assertions around the peak of 6.
