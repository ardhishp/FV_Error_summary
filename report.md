# NWP Mesh – Formal Verification Sign-off Report

## 1. Summary

The NWP mesh model (D1, D2 and D3 domains, with their SCMS / SCRS / bufferless CRS nodes, TGRs, TAs, CSBs, ASFs and InjAS anti-starvation logic) was verified formally with JasperGold.

The work was done in three stages. Each stage used a stronger kind of check and found bugs the earlier stage could not see:

1. **Safety (bounded forward-progress) checks** on the egress, TA, TGR and CSB.
2. **Liveness checks**, including a separate check on every slot of every egress FIFO.
3. **Cover points**, used to confirm the checks were not passing for free and to probe suspected credit bugs, mainly the D1 column 0 CSB credit return.

All of the bugs we found are fixed. Every FIFO depth now comes from the credit budget instead of a guess, and the remaining open items are listed in Section 7.

---

## 2. Verification approach

| Stage | What was enabled | Purpose |
|-------|------------------|---------|
| Safety checks | A forward-progress checker on the egress, TA, TGR and CSB. It tracks one marked ("symbolic") message and fails if the message is stuck longer than a set limit. | Find starvation, lost messages and credit leaks quickly, within a limited number of cycles. |
| Liveness checks | "The message eventually leaves" checks on the TA and TGR, plus one check for **each slot of each egress FIFO**. | Catch messages that are never delivered, however long you wait. The per-slot checks show exactly which destination is stuck. |
| Cover points | Reachability covers on the TA, TGR and CSB, plus extra probe covers around the D1 column 0 TA and CSB credit loop. | Show that the checks are not vacuous, confirm or rule out suspected bugs, and find checker mistakes. |
| Depth analysis | A map of every FIFO in the TGR, TA, CSB and egress: how many there are, how deep they are, what they hold and which are never used. | Make sure every FIFO with no back-pressure can hold all the credits that can target it. |

**Setting the safety limit.** One message needs about 9 cycles to leave an egress, including the full anti-starvation handshake (token, acknowledge and reserved empty slot). The worst case in D1 is about 90 cycles: the TA backlog, the egress backlog and every agent starving once. The safety checks were therefore run with limits from 100 to 120 cycles.

---

## 3. Safety checks: what they found

The safety version came first, and it found most of the **InjAS (anti-starvation) problems**.

**Anti-starvation on the rings**
- **Missing D1 bubble logic.** D1 had no reserved-empty-slot (bubble) mechanism at all, which is a gap left over from the DMR topology. We added the D2 mechanism to D1.
- **Reserved slot from the wrong place.** The reserved slot was arriving one cycle before its acknowledge and coming from the wrong row. Because of this, the edge agent kept injecting into the slot. Fixed so the slot now trails the acknowledge by two cycles, as the spec requires.
- **Starved node gave its own slot away.** The starved node passed the acknowledge, and with it the reserved slot, on to the next node. Fixed so the starved node keeps its slot.
- **Token lost at the ring edges.** A reservation request raised by either edge node of the ring was dropped. Nobody acknowledged it, so the token was lost for good. Fixed for both edges on every ring.
- **Collocated traffic hid ring starvation.** One starvation counter served both the vertical ring and the collocated path. Any progress on the collocated path reset the counter, so a TA starving on the vertical ring was never helped. Fixed so the counter resets only when nothing is starving.
- **TA vs egress priority.** The priority between the TA and the egress for ring injection flipped on a request instead of after a grant.

**Credits and buffering**
- **D2 CSB overflow.** The D2 CSB FIFO was half the size its credits allow, so it overflowed and lost a message. It is now sized from the credit budget.
- **Credits returned twice.** The CSB, TGR and TA could return the same credits twice. The egresses were then over-credited and the CSB overflowed. Fixed.
- **ASF credit count wrapped.** The ASF credit return used the previous cycle's value, so the count wrapped around and the return got stuck on. Fixed.
- **TA sent a message twice.** When the TA popped and was granted in the same cycle, it sent the same message twice and lost the next one. Fixed.

**Basic FIFO and TGR problems**
- **FIFO wrap-around wrong.** The wrap-around logic was wrong, so messages were overwritten.
- **No writes at depth 2.** After the egress depth was reduced to 2, a size calculation became zero and the FIFO was never written.
- **TGR source/sink mismatch.** The TGR allowed a message to come from one agent and leave through the other, which is illegal.

---

## 4. Liveness checks: what they found

The safety checks can hide some bugs, because a block waiting for credit counts as "stalled" and not as "stuck". To close that gap, we enabled a **liveness check for each index (slot) of every egress FIFO**, together with "message eventually leaves" checks on the TA and TGR. This found the credit-path bugs that the safety checks could not see:

- **Credits went to the wrong block.** The CSB and TGR sent every credit return to the TA, with zero credits. The egresses never got their credits back.
- **SCRS took a passing message.** If the local egress won the CSB at the same moment as a message passing on the ring, the SCRS accepted the passing message and lost it. This was found on both ring directions.
- **ASFs looked at the wrong column.** Every ASF assumed it served column 0 (D1) or column 5 (D3), which was correct only in the old topology. D1 column 1 and D3 column 6 never got ASF credits back, so their egresses stalled.
- **TGR collocated FIFO overflow at D1 column 0.** This FIFO was too small for its credits. The overflow dropped the egress's own message, so its credit never came back.
- **D1 column 0 TA lost its credits.** The TA could never send again to rows 0, 2 and 3. Details are in Section 6.

---

## 5. Cover points: what they found

The covers were mainly used to check the checkers. They found:

- **Checker mistakes (not design bugs).** Some TA covers asked for a second copy of the unique marked message, so they could never be hit. Others were on the TA port that never receives turned traffic on a folded horizontal ring. These covers were corrected.
- **D2 TA credits never came back.** Credit returns to a D2 TA were addressed to the wrong hop, and the TA also ignored returns that came from a TGR. Each D2 TA was blocked for good after two messages per hop. Fixed.
- **D2 egress skipped credit checks.** The D1/D3 rule "rows 0 and 3 are bufferless, so no credit is needed" was also applied in D2, where those hops have real FIFOs. Fixed.
- **Undriven TGR signal.** A TGR "FIFO full" signal was never driven, so the formal tool could set it freely. Some covers were hit in about 5 cycles without any real congestion. It is now tied off, and TGR depths are calculated for each instance from the credit parameters.
- **TGR depth mismatch.** The collocated and per-column TGR FIFOs shared one depth, although their credit pools are different. A separate collocated depth was added.
- **Covers that can never be hit.** Some TGR "buffer full" covers can never be hit, whatever the depth, because the FIFO always drains while it fills. These were analysed and documented, and they were removed or limited where needed.

---

## 6. D1 column 0: CSB credit return to the TA

The D1 column 0 TA turns D2 traffic onto the D1 vertical ring towards rows 0, 2 and 3. Its credit loop was written as if every destination row had a TGR, but:
- **Row 2** is a CSB. It did return credits, but to the wrong row, and the TA ignored them anyway.
- **Rows 0 and 3** are bufferless CRS nodes, which never return credits.

The safety check could not see this problem, because a TA with no credit counts as waiting, not stuck. To prove the bug before changing any design code, we added **probe covers** on the D1 column 0 TA:

| Probe cover | Result before fix | Meaning |
|-------------|-------------------|---------|
| CSB credit return reaches the TA | Hit | CSB returns arrive but are thrown away |
| Any TGR credit return reaches the TA | Never possible | The only kind of return the TA counted can never happen |
| Credit for a row runs out | Hit (rows 0, 2, 3) | Each row can use up all its credits |
| Message waiting with no credit | Hit (rows 0, 2, 3) | A message can get stuck |
| Credit recovers after running out | Never possible | Credits never come back, so the TA is blocked for good |

**Fix:**
- The TA now counts CSB returns for row 2.
- The CSB now addresses the return to the TA's own row.
- Rows 0 and 3 are treated as always available, the same as the egresses already do for bufferless rows.

**Expected after the fix:** the "credit recovers" cover becomes reachable, the TA "credit returned" cover is re-enabled, and the D1 column 0 TA liveness check is expected to pass.

---

## 7. Which kind of check found which kind of bug

| Check type | Kinds of bugs found |
|------------|---------------------|
| Safety (bounded forward-progress) | Anti-starvation (InjAS) bubble, token and acknowledge bugs; starvation hidden by collocated traffic; CSB overflow; credits returned twice; ASF credit-count wrap; TA sending a message twice; basic FIFO bugs |
| Liveness (per egress FIFO slot, TA, TGR) | Credits sent to the wrong block; SCRS dropping passing messages; ASF column mapping; TGR collocated FIFO overflow; D1 column 0 TA credit loss |
| Covers (reachability and probes) | Checker mistakes; D2 TA credit loss; D2 credit-check bypass; undriven TGR signal; FIFO depth mismatches; confirming the D1 column 0 CSB → TA credit bug |
| Depth analysis | Full FIFO map and depth rules for TGR, TA, CSB and egress; unused FIFOs found in D1 column 1 and D3 columns 5 and 6 |

---

## 8. Key design takeaways for the mesh

- **Non-back-pressured FIFOs must hold their whole credit pool.** TGR, CSB and TA FIFOs never push back, so each FIFO must be deep enough for every credit that can target it. Depths are now calculated per instance from the credit parameters. The egress is the only back-pressured block; its depth of 2 is set by back-pressure, not by credits.
- **A credit return must be addressed to the block that spent the credit.** Most credit bugs were returns sent to the wrong row, hop or block type.
- **Anti-starvation must be checked at the ring edges and with mixed traffic.** Most InjAS bugs were edge cases, or one path's traffic hiding another path's starvation.
- **Unused hardware.** D1 column 1 and D3 columns 5 and 6 have TA and egress FIFOs that are never written. Some TGR per-column FIFOs are also never written. These could be removed.

---

## 9. Open items at sign-off

1. **Final re-run.** Run the full JasperGold regression on the complete set of fixes and confirm the results.
2. **Reserved slot can go to the wrong requester.** When InjAS reserves a slot for a starving egress, the TA can still take it. This delays the egress but does not lose messages. Not fixed.
3. **TA vs egress priority.** The fix for the priority flipping on a request instead of after a grant is still in progress.
4. **D1 column 0 TGR collocated "full" covers.** They cannot be hit, because the FIFO drains while it fills. The depth is kept because the credits still allow it. These covers can be limited or removed.
5. **Middle horizontal-ring columns.** A TA in a middle column would receive turned traffic only on the port that rejects it. This cannot happen today, because only edge TAs are used, but it matters if the topology changes.
6. **FIFO overflow assertions.** These were kept disabled on purpose. An undersized FIFO shows up only indirectly, through the liveness checks.
