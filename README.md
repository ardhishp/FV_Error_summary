# Mesh FV – Fix Summary (2026-11-29 → 2026-12-01)

Short version for the meeting. Full details are in `FV_failure_debug_log.md` (item # in brackets).
Every fix has been compile-checked with slang. **JasperGold re-runs are pending for all of them.**

## Top issues (highest impact first)
| # | Issue | Effect | Fix |
|---|-------|--------|-----|
| 1 | **Credit return sent to the wrong place** [#4] | `&&` instead of `&` meant every return went to the TA with 0 credits, and the `dst` match covered only one egress type. Egress credits were never refilled. | `&` and `dst != TA` in `crs_csb`, `cms_tgr` |
| 2 | **Credits returned twice** [#8] | The next return included credits already in flight. The accumulator underflowed to 127, egresses were over-credited, and the FIFO overflowed. | Drop the `num_credits == acc` term from the return-request clear (10 lines in `crs_csb`, `cms_tgr`, `cms_ta`) |
| 3 | **InjAS token lost on the ring** [#1, #3] | A reserve request from an edge hop was dropped, so the token disappeared and no node could ever reserve again. | `mesh_ring`: forward sink-edge requests and loop acking-edge requests back to themselves |
| 4 | **ASF never returns credits to D1 col1 / D3 col6** [#9] | Each ASF was hard-wired to one source column, so these TGRs ran out of ASF credits permanently. | New ASF parameter `EDGE_COL` = the column actually on that ring |
| 5 | **SCRS drops a passing ring message** [#6, #7] | The ring was acknowledged even when the local egress won the CSB mux, so the message was lost. | `crs_top`: `vring_*_ready_out &&= *_colloc_csb_gnt[0]` |
| 6 | **Anti-starvation counter reset by the other requester** [#10] | Colloc grants kept resetting the shared counter, so the TA on the vring could starve indefinitely. | Reset or block the counter only when **no** requester is still starved |

---

## D1 (Domain 1)
| Failure | Root cause | Fix | File |
|---------|------------|-----|------|
| col0 row1 egress `fwd_prog` [#1, #3] | InjAS reserve requests from the ring's edge hops were dropped, so the token was lost | Edge-request forwarding and self-ack loopback | `mesh/sva/mesh_ring.sv` |
| col0 row1 TA `fwd_prog` [#10] | Colloc progress reset the shared InjAS counter, hiding TA starvation | `injas_progress` counts only when nothing is starved | `common/injection_anti_starvation.sv` |
| col0 row2 CSB `fwd_prog` [#8] | Double credit return, leading to accumulator underflow and FIFO overflow | Request clear no longer requires `num_credits == acc` | `cms/crs_csb.sv`, `cms/cms_tgr.sv`, `cms/cms_ta.sv` |
| col1 row1 egress slot / TGR liveness [#9] | The col1 ASF counted and returned credits only for col0 | `EDGE_COL = colid` | `mesh/sva/asf.sv`, `mesh/sva/mesh_top.sv` |
| row3 bufferless CRS egress liveness | That run used the old `&&` code (see #4) | Already fixed; needs a fresh elaboration | – |

## D2 (Domain 2, 8-hop full ring)
| Failure | Root cause | Fix | File |
|---------|------------|-----|------|
| hop0 egress slot check [#4] | Credit return `&&` bug and wrong `dst` match | `&` and `dst != TA` | `cms/crs_csb.sv`, `cms/cms_tgr.sv` |
| hop0 egress FIFO[4] / FIFO[5] slot checks [#6, #7] | An SCRS acknowledged a passing ring message when its own egress won the CSB mux | Ring ready gated by `gnt[0]` | `cms/crs_top.sv` |
| hop0 TA `fwd_prog` [#5] | The TA latched the FIFO head before the pop, so one message was duplicated and the symbolic one lost | Load from `rd_data_next` | `cms/cms_ta.sv` |
| hop1 CSB `fwd_prog` [#2] | CSB depth 12 was smaller than the credit budget (about 24 per side), so the FIFO overflowed | `D2_CSB_BUFFER_DEPTH` (24) computed from the credit budget | `mesh/sva/mesh_top.sv`, `cms/crs_csb.sv` |

## D3 (Domain 3)
| Failure | Root cause | Fix | File |
|---------|------------|-----|------|
| col6 row1 (bounded, would fail) [#9] | The D3→D2 ASF assumed source col 5 | `EDGE_COL` set to the D3 column on that ring | `mesh/sva/asf.sv`, `mesh/sva/mesh_top.sv` |

## Shared modules (a fix here affects every domain)
`mesh_ring`, `injection_anti_starvation`, `asf`, `cms_tgr`, `cms_ta`, `crs_csb`, `crs_top`

---

## Why these bugs are found now and not earlier
1. **New, sharper checks.**
   - The per-slot FIFO liveness check (`AST_slot_msg_in_eventually_out`) tracks each message slot by slot. Before it, the checks only looked at the head of a FIFO or at a single symbolic message.
   - Bugs it caught: #4, #6, #7 and #9.
2. **One bug was hiding the next.**
   - The `&&` credit-return bug (#4) meant egress credits were never refilled, so very little traffic flowed.
   - Once it was fixed, traffic flowed normally and that exposed SCRS dropping passing messages (#6, #7) and the double credit return (#8).
   - The InjAS token-loss fixes (#1, #3) made anti-starvation work at all, which then exposed the shared-counter starvation (#10).
3. **The topology changed but the code was not fully updated.** Some code still assumed the old layout:
   - D2 moved to an 8-hop full ring, but the CSB depth stayed hard-coded at 12 (#2).
   - D1/D3 moved to one ASF per column (`NUM_SRC_NODE = 1`), but the ASF still assumed column 0 or column 5 (#9).
4. **Shorter counterexamples.**
   - With the masking bugs removed, the failing traces became short enough to find quickly. Example: the D1 col1 egress failure went from 8+6 cycles in about 7k s to 7+1 cycles in about 1.3k s.
   - Earlier runs often ended bounded or timed out before reaching these failures.
5. **Vacuous or ungated checks were hiding real results.**
   - Gating the checks (`ENABLE_SLOT_CHECKS`, `ENABLE_CHECKS`, cover guards) removed unreachable and vacuous results.
   - The remaining failures are now meaningful instead of being lost in noise.
6. **Tighter forward-progress bounds.** The `fwd_prog` sweeps (for example, TA 100–120 cycles) expose long waits that a pure liveness run does not report quickly (#10).

## Checker / environment changes
- **New checks:**
  - Per-slot FIFO liveness `AST_slot_msg_in_eventually_out` (egress, colloc and TGR FIFOs).
  - Egress credit overflow and underflow checks.
  - Egress-vs-TA arbitration checks.
- **Gating so that no checks or covers are vacuous:**
  - Slot checks are enabled only where traffic is possible: D2 and D1 col0 (`ENABLE_SLOT_CHECKS`).
  - Arbitration checks are enabled only on D1 col0 and D2 (`ENABLE_CHECKS`).
  - TGR buffer-full covers are guarded on D1 col1 and D3, where they cannot be reached.

## Open items
1. Re-elaborate in JasperGold and re-run all of the above. `D1_R1_tgr.fsdb` came from a run elaborated before the #9 fix.
2. Confirm with RTL whether the real design also resets the InjAS counter on either path [#10]. If it does, report it as a design starvation issue.
3. A reserved InjAS slot can still be taken by the egress instead of the starved TA.
4. Check the D1/D3 CSB depths against their credit budgets (D2 was fixed in #2).

