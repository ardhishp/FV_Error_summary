# NWP Mesh – Formal Verification Summary

## Asserts

| Assert | Failing instance | Issue resolved |
|---|---|---|
| `ASR_SAFETY_count_must_not_cross_max` (egress forward progress) | D1 col0 row1 egress | The anti-starvation token was lost at the top end of the D1 ring: a request from the end node was never answered, so a starved node could never be helped again. |
| `ASR_SAFETY_count_must_not_cross_max` (egress forward progress) | D1 col0 row1 egress | Same token loss at the other end of the D1 ring, in the opposite direction. |
| `ASR_SAFETY_count_must_not_cross_max` (CSB forward progress) | D2 SCRS hop 1 CSB | The CSB buffer was half the size its credits allow, so it overflowed and lost a message. Its size is now calculated from the credits. |
| `AST_slot_msg_in_eventually_out` | D2 SCMS hop 0 egress | Credit returns were sent to the TA instead of the egress, and with zero credits, so the egress waited forever. |
| `ASR_SAFETY_count_must_not_cross_max` (TA forward progress) | D2 SCMS hop 0 TA | The TA sent one message twice and lost the next one when it emptied and sent in the same cycle. |
| `AST_slot_msg_in_eventually_out` | D2 SCMS hop 0 egress | A D2 node accepted a message that was only passing by on the ring and dropped it (seen in both ring directions). |
| `ASR_SAFETY_count_must_not_cross_max` (CSB forward progress) | D1 col0 row2 CSB | The same credits could be returned twice, so senders got too many credits and the CSB overflowed. |
| `AST_slot_msg_in_eventually_out` | D1 col1 row1 and D3 col6 row1 egress | Every ASF assumed it served the first column, so the second column never got its credits back and its egress stalled. |
| `ASR_SAFETY_count_must_not_cross_max` (TA forward progress) | D1 col0 row1 TA | One starvation counter served both ring and local traffic; local progress kept resetting it, so the TA starving on the ring was never helped. |
| `AST_slot_msg_in_eventually_out` | D1 col0 row1 egress | The TGR local buffer was smaller than its credits allow; it overflowed and dropped the egress's own message, so that credit never came back. |

## Covers

| Cover | Failing instance | Issue resolved |
|---|---|---|
| `COV_symb_msg_entered_ta`, `COV_symb_presented_*` | All TAs | The covers needed a second copy of a message that exists only once, so they could never be hit. The covers were corrected. |
| `COV_ta_*_presented`, `COV_*_nexthop_*`, tagged covers | All TAs | The covers watched the TA port that never receives turned traffic on the folded horizontal ring. They now watch only the receiving port. |
| `COV_tgr_all_buffers_congested` | D2 hops 0 and 3 TGR | Showed that D2 egresses skipped their credit checks because a D1/D3-only rule was also applied in D2. The rule is now limited to D1/D3; the cover was removed as impossible. |
| `COV_ta_credit_returned` | D2 TAs | D2 TA credits never came back: returns were addressed to the wrong hop and the TA ignored some of them. Both fixed. |
| `COV_d1_ta_*` (probe covers) | D1 col0 row1 TA | Proved that the D1 TA lost its credits for rows 0, 2 and 3 for good. The TA now accepts the right returns and treats the bufferless rows as always available. |
| `COV_*_valid_out_after_noncolloc_buffer_full` | D1 col0 and D2 TGR | Hit in about 5 cycles because a TGR "full" signal was never driven. It is now tied off, and every TGR and TA buffer size is calculated per instance from its credits. |
| `COV_*_valid_out_after_colloc_buffer_full` | D1 col0 and D2 TGR | Local and per-column TGR buffers shared one size although their credit pools differ, so one kind could never fill. They now have separate sizes. |
| `COV_*_valid_out_after_colloc_buffer_full` | D1 col0 TGR | Can never be hit because the buffer always drains faster than it can fill. Documented; no change. |
| `AST_*:precondition1` (anti-starvation) | D1, D2 and D3 ring nodes | The new anti-starvation checks were also placed where a node can never inject, starve or take the token (ring ends, nodes without a vertical ring, nodes with a single upstream sender). They are now switched off there. |

## Anti-starvation counters

Each node used one starvation counter for two different kinds of waiting: waiting for a slot on the ring, and waiting to hand a message to its own local block. As a result, one short wait on each side could add up and look like a long wait, and progress on one side could hide real starvation on the other. Following the design specification, the model now keeps two separate counters per direction, one for the ring and one for local traffic. Each counter only counts its own waiting and only resets when its own message gets through. Both still share a single anti-starvation token, so a starving node asks for help once, and the reserved empty slot serves both kinds of traffic.

## CSB buffer size

A review of the CSB buffer sizes showed they were one entry larger than needed: the node's own local credit was counted twice, although each of the two CSB buffers can only ever receive one of them. The D2 CSB size went from 24 to 23 and the D1 CSB size from 10 to 9, and new covers check that each CSB buffer can actually become full.
