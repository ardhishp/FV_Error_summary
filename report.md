# NWP Mesh – Formal Verification Summary

## Asserts

| Assert | Failing instance | Issue resolved |
|---|---|---|
| `ASR_SAFETY_count_must_not_cross_max` (egress) | D1 col0 row1 egress | Domain 1 ring had no reserved empty slot for a starved node |
| `ASR_SAFETY_count_must_not_cross_max` (egress) | D1 col0 row1 egress | Reserved empty slot arrived too early and from the wrong row |
| `ASR_SAFETY_count_must_not_cross_max` (egress) | D1 col0 row1 egress | Starved node gave its own reserved slot away |
| `ASR_SAFETY_count_must_not_cross_max` (egress) | D1 col0 row1 egress | Buffer wrap-around overwrote messages |
| `ASR_SAFETY_count_must_not_cross_max` (egress) | D1 col0 row1 egress | Buffer was never written after its size was reduced |
| `ASR_SAFETY_count_must_not_cross_max` (egress) | D1 col0 row1 egress | Anti-starvation token was lost at both ends of the ring |
| `ASR_SAFETY_count_must_not_cross_max` (TGR) | D2 SCMS TGR | A message could enter from one agent and leave through the other |
| `ASR_SAFETY_count_must_not_cross_max` (TGR) | D2 SCMS TGR | ASF credit count wrapped around and got stuck |
| `ASR_SAFETY_count_must_not_cross_max` (TA) | D1 col0 row1 TA | TA and egress swapped priority at the wrong time |
| `ASR_SAFETY_count_must_not_cross_max` (TA) | D1 col0 row1 TA | Local traffic hid ring starvation, so the TA was never helped |
| `ASR_SAFETY_count_must_not_cross_max` (TA) | D2 SCMS hop 0 TA | TA sent one message twice and lost the next one |
| `ASR_SAFETY_count_must_not_cross_max` (CSB) | D2 SCRS hop 1 CSB | CSB buffer was too small for its credits and overflowed |
| `ASR_SAFETY_count_must_not_cross_max` (CSB) | D1 col0 row2 CSB | The same credits were returned twice |
| `AST_slot_msg_in_eventually_out` | D2 SCMS hop 0 egress | Credits were returned to the wrong block |
| `AST_slot_msg_in_eventually_out` | D2 SCMS hop 0 egress | A node grabbed a passing message and lost it (both ring directions) |
| `AST_slot_msg_in_eventually_out` | D1 col1 row1 and D3 col6 row1 egress | ASFs served the wrong column, so credits never came back |
| `AST_slot_msg_in_eventually_out` | D1 col0 row1 egress | TGR local buffer was too small and dropped a message |

## Covers

| Cover | Failing instance | Issue resolved |
|---|---|---|
| `COV_symb_msg_entered_ta`, `COV_symb_presented_*` | All TAs | Covers needed a second copy of a unique message (checker mistake) |
| `COV_ta_*_presented`, `COV_*_nexthop_*` | All TAs | Covers were placed on a TA port that never receives turned traffic |
| `COV_tgr_all_buffers_congested` | D2 hops 0 and 3 TGR | D2 egress skipped its credit checks |
| `COV_ta_credit_returned` | D2 TAs | D2 TA credits never came back |
| `COV_d1_ta_*` (probe covers) | D1 col0 row1 TA | D1 TA credits for rows 0, 2 and 3 never came back |
| `COV_*_valid_out_after_noncolloc_buffer_full` | D1 col0 and D2 TGR | An undriven signal made covers pass falsely; TGR buffer sizes recalculated |
| `COV_*_valid_out_after_colloc_buffer_full` | D1 col0 and D2 TGR | Local and per-column TGR buffers needed different sizes |
| `COV_*_valid_out_after_colloc_buffer_full` | D1 col0 TGR | Cover can never be hit because the buffer drains while it fills (documented) |
| `AST_*:precondition1` (anti-starvation) | D1, D2 and D3 ring nodes | Anti-starvation checks were placed where a node can never inject, starve or take the token; removed there |

## Anti-starvation counters

Each node used one starvation counter for two different kinds of waiting: waiting for a slot on the ring, and waiting to hand a message to its own local block. As a result, one short wait on each side could add up and look like a long wait, and progress on one side could hide real starvation on the other. Following the design specification, the model now keeps two separate counters per direction, one for the ring and one for local traffic. Each counter only counts its own waiting and only resets when its own message gets through. Both still share a single anti-starvation token, so a starving node asks for help once, and the reserved empty slot serves both kinds of traffic.
