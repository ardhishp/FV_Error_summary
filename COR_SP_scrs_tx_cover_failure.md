# SCRS FPV – Backtrace of Unreachable Covers

Each table lists the signals in the order they were traced, starting at the cover expression and moving back towards the design inputs and parameters. Read a table top to bottom to follow the reasoning.

Common hierarchy prefix: `scrs.scms_pld`
RTL path: `src/rtl/scms/` · FV path: `static/jasper/scrs/`

---

## 1. IVGO Agent-Egress Arbiter – `p7_arbiter_fairness_check:precondition1`

**Cover:** `TOP_IVGO_RING_INSTANCE.top_ivgo_ring.CREATE_AGT_EGR_IF_PRESENT.agt_egr_ctl.AgtEgrArbPerDir[0|1].agt_egr_arb.pkt_arb_non_asf.scms_nto1_arbiter_fv_inst.p7_arbiter_fairness_check:precondition1`
**Expression:** `GrantUnnnH[symb_requestor_vc_a]`
**Jasper result:** Unreachable (AMcustom5, Infinite)

| # | Signal | Location | Why traced | Meaning |
|---|---|---|---|---|
| 1 | `GrantUnnnH[symb_requestor_vc_a]` | `fv_scms_arbiter.sv` (p7) | It is the cover expression | Arbiter grants requester `vc_a` |
| 2 | `symb_requestor_vc_a` | `fv_scms_arbiter.sv` | Index used by the cover | Free, stable requester index chosen by Jasper; the cover holds if any requester is ever granted |
| 3 | `GrantNonASFUnnnH` → `GrantPerVCU129H[dir]` | `scms_controller_arb_asf.vs` : 109–125 | Checker is bound to `pkt_arb_non_asf`, so this is the real grant | Arbiter picks one VC (destination queue) |
| 4 | `RequestNonASFUnnnH` = `RequestUnnnH & ~NeedsASFMaskUnnnH` | `scms_controller_arb_asf.vs` : 101 | An arbiter only grants a requester | Non-ASF requests reaching the arbiter |
| 5 | `MaskQualReqU129H[dir][vc]` | `scms_agt_egr_ctl.vs` : 528 | Source of the arbiter request | VC has a packet waiting and has credits |
| 6 | `ArbReqPerVCU129H[dir][vc]` | `scms_agt_egr_ctl.vs` : 522 | Request needs a non-empty queue | VC has a packet and belongs to this direction |
| 7 | `MessageIsEmptyPerVCUnnnH[vc]` | `agt_pkt_ctl` output | Queue becomes non-empty only through a write | 1 = queue empty |
| 8 | `LogMessageIntoListOnVcPerPortU128H`, `WrEnaU128H[port]` | `scms_agt_egr_ctl.vs` : 460–465 | Only way a packet enters a queue | Write the packet into RF and add it to its VC queue |
| 9 | `MsgValidU128H[port]` | `scms_agt_egr_ctl.vs` : 446 | Write requires a valid packet | Agent packet valid at U128H |
| 10 | `MsgValidU127H[port]` | `scms_agt_egr_data_mover.vs` : 157/163 | Previous stage of #9 | Agent packet enters the egress pipeline |
| 11 | `AgtAddUnnnH_iv_go_is_valid[port]` | `scms_pld.v` : 5163/5169 | Direct source of #10 | IVGO agent add-port valid, inside the design |
| 12 | `nip_0/1_add_iv_go_is_valid` | Chip input pin | Primary input reached; look for constraints | Local agent sends an IVGO packet |
| 13 | `CPID_1_NIP_ADD_PORTS_are_not_enabled_for_scrs_in_IVGO` | `scrs_ivgo_fv.sv` : 1030, made an assumption by `pre_fpv.tcl` : 48 | Constraint found on the pin | Forces all IVGO add valids to 0 |
| 14 | `strap_add_port_used_ivgo == 2'b00` | `straps.tcl` | Configuration cross-check | SCRS has no IVGO agent add port |

**Reason for failing:**
SCRS has no IVGO agent add port, and the environment assumption keeps the IVGO add-valid pins at 0. No packet ever enters the IVGO agent-egress queue, so no VC ever requests and the arbiter never grants. `GrantUnnnH[vc_a]` can therefore never be 1. This follows from the configuration and is not a bug. **Fix:** waive the cover, citing `strap_add_port_used_ivgo = 0` and `CPID_1_NIP_ADD_PORTS_are_not_enabled_for_scrs_in_IVGO`.

---

## 2. Agent-Egress Freed-Slot Deferral FIFO – `AR_Common_FifoN_WriteOnFull_Impl:precondition1`

**Cover:** `TOP_AD_RING_INSTANCE.top_ad_ring.CREATE_AGT_EGR_IF_PRESENT.agt_egr_ctl.agt_pkt_ctl.NoGeneratePerVCSlotIDReleaseInfo.DeferralBufferInstances.free_deferral_buffer_0.AR_Common_FifoN_WriteOnFull_Impl:precondition1`
(the same root cause applies to all rings, `agt_pkt_ctl`/`tgr_pkt_ctl`, `buffer_0`/`buffer_1`)
**Expression:** `FifoIsFullUnnnH && !PerformReadUnnnH`
**Jasper result:** Bounded. It is structurally unreachable, but Jasper has not proven that formally.

| # | Signal | Location | Why traced | Meaning |
|---|---|---|---|---|
| 1 | `FifoIsFullUnnnH` | `scms_fifo_n.vs` : 365 | It is in the cover expression | `count == ENTRIES` (2) |
| 2 | `ValidCountCurrentUnnnH` (= `DbgStateDeferBufValidCount0UnnnH`) | `scms_fifo_n.vs` : 349–352, 532 | Full depends on the count | Number of parked slot IDs (+1 on write, −1 on read) |
| 3 | `PerformWriteUnnnH` = `LoadFreedSlot0DeferralBufferUnnnH` | `scms_linklist_2w2r_1f.vs` : 1020 | Count goes up only on a write | Park a freed slot ID (defer is always on) |
| 4 | `TakeMessageOffListOnVcU130H[0]` | `scms_agt_egr_ctl.vs` : 582 | Source of the write | DSC packet taken off its VC queue |
| 5 | `ArbWinGrantU130H[0]` ← `ArbWinGrantU129H[0]` | `scms_agt_egr_ctl.vs` : 539, 546 | Take happens after an accepted grant | VC chosen and accepted |
| 6 | `GrantAcknowledgeU129H[0]` = `MeshInitDoneUnnnH && !PickAgainU131H` | `scms_agt_egr_ctl.vs` : 538 | Controls whether a new write can happen | Accept a new packet only if none is retrying |
| 7 | `PerformReadUnnnH` = `CommitDeferredFreedSlotUnnnH[0]` = `ArbWonU132H && !BPReqPerDirU132H` | `scms_agt_egr_ctl.vs` : 584 | Count goes down only on a read | Packet won the ring, so release its slot ID |
| 8 | `ArbWonU132H[0]` ← `ArbWonU131H[0]` / `RFArbWonU131H` | `scms_agt_egr_ctl.vs` : 602 | Source of the read | Packet's ring bid won |
| 9 | `RFNewReqU131H[0]`, `RdEnaU131H[0]` | `scms_agt_egr_ctl.vs` : 648 | When the ring bid happens | Packet bids for the ring slot |
| 10 | `PickAgainU131H[0]` = `(RFNewReqU131H \|\| PickAgainU132H) && !RFArbWonU131H` | `scms_agt_egr_ctl.vs` : 537 | Links the read side back to the write side (#6) | Bid lost, so retry |
| 11 | `MERGE_131H_INTO_130H` / `AD_AGT_MERGE_131H_INTO_130H = 1'b1` | `scrs.sv` : 43 → `scms_ring.vs` : 607 | Boundary: the parameter that sets bid timing | U131H is merged into U130H: the bid and its win/lose result happen in the same cycle as the take |
| 12 | `FREE_DEFER_BUFFER_DEPTH = 2` | `scms_linklist_2w2r_1f.vs` : 47 | FIFO size cross-check | Sized for the older non-merged pipeline |

**Reason for failing:**
With `MERGE_131H_INTO_130H = 1`, a packet bids for the ring in the same cycle it is taken. If the bid loses, `PickAgainU131H` immediately blocks the next grant acknowledge, so no new take (write) happens. If it wins, its slot ID is read in the next cycle, which is the same cycle the next take can write. The deferral FIFO therefore never holds more than one slot ID, and with 2 entries it can never be full. The result is "bounded" rather than "unreachable" because proving it needs the invariant count ≤ 1, which Ht and Hp did not find. This is not a bug. **Fix:** add a helper assertion `DbgStateDeferBufValidCount0/1UnnnH <= 1`, prove it with N/AM/I/Hp, then waive the cover.

---

## 3. IVGO Ring Injection Arbiter – `R_ValidBid_NoRingBlocks_AgtEgrMustArbWon:precondition1`

**Cover:** `TOP_IVGO_RING_INSTANCE.top_ivgo_ring.tx_ring_coloc_arbctl.tx_ring_arbctl.VRingArb_Asserts_PerDir[0|1].R_ValidBid_NoRingBlocks_AgtEgrMustArbWon:precondition1`
**Expression:** `AgtEgrRingBidValidU131H[dir] && NoRingPktAndInjBlockingAgtEgrU131H[dir]`
**Jasper result:** Unreachable (AMcustom5, Infinite)

| # | Signal | Location | Why traced | Meaning |
|---|---|---|---|---|
| 1 | `AgtEgrRingBidValidU131H[dir]` | `scms_tx_ring_arb_ctl.vs` : 81, 522 | First term of the trigger | Agent egress is bidding for the ring slot |
| 2 | `NoRingPktAndInjBlockingAgtEgrU131H[dir]` | `scms_tx_ring_arb_ctl.vs` : 508 | Second term of the trigger (not needed once #1 is 0) | No pass-through, no reservation, no DFX block, TA not ahead |
| 3 | `AgtToRingReqU131H` = `AgtBPToRingReqU131H \| AgtRFToRingReqU131H` | `scms_ring.vs` : 557, 1083 | Source of #1 | Agent bid = bypass bid OR stored (RF) bid |
| 4 | `BPToRingReqU131H[dir]` | `scms_agt_egr_ctl.vs` : 663 | Bypass branch | Bypass packet wants the ring |
| 5 | `BPReqPerDirPortU131H[dir][port]` | `scms_agt_egr_ctl.vs` : 429–434 | Source of #4 | Bypass allowed only when a packet just arrived and all is idle |
| 6 | `RFToRingReqU131H[dir]` | `scms_agt_egr_ctl.vs` : 668–679 | Stored-packet branch | Packet read from RF wants the ring |
| 7 | `RFToRingGrantU131H` ← `RFToRingGrantU130H` = `\|(TakeMessageOffListOnVcU130H & ~ColocReqMask)` | `scms_agt_egr_ctl.vs` : 647, 708 | Source of #6 | A stored packet was taken and is heading to the ring |
| 8 | `TakeMessageOffListOnVcU130H` ← `GrantPerVCU129H` ← `MaskQualReqU129H` ← `!MessageIsEmptyPerVCUnnnH` | `scms_agt_egr_ctl.vs` : 582, 528, 522 | A take needs a queued packet | Same VC-queue chain as cover 1 |
| 9 | `WrEnaU128H` ← `MsgValidU128H` | `scms_agt_egr_ctl.vs` : 446, 460 | A queued packet needs a write | Packet written into RF |
| 10 | `MsgValidU127H[port]` | `scms_agt_egr_data_mover.vs` : 157/163 | Both branches (#5 and #9) start here | Agent packet enters the egress pipeline |
| 11 | `AgtAddUnnnH_iv_go_is_valid` ← `nip_0/1_add_iv_go_is_valid` | `scms_pld.v` : 5163/5169 | Primary input reached | IVGO agent add-port valid |
| 12 | `CPID_1_NIP_ADD_PORTS_are_not_enabled_for_scrs_in_IVGO` | `scrs_ivgo_fv.sv` : 1030 (assumed) | Constraint on the pin | IVGO add valids forced to 0 |

**Reason for failing:**
Agent egress can bid for the ring by two routes: bypass or a stored (RF) packet. Both need an agent packet to arrive first (`MsgValidU127H`). On the IVGO ring, SCRS has no agent add port and the assumption keeps the add valids at 0. Agent egress therefore never bids, `AgtEgrRingBidValidU131H` is always 0, and the trigger can never fire. This is not a bug. **Fix:** waive the cover with the same justification as cover 1.

---

## 4. IVGO Ring Output, DSC Direction – `AR_Tx_CringOutForMe_NotValid:precondition1`

**Cover:** `TOP_IVGO_RING_INSTANCE.top_ivgo_ring.V_AND_H_ARBCTL_ASSERTS[0].AR_Tx_CringOutForMe_NotValid:precondition1`
**Expression:** `TxRingOutPerDirU131H[0].dest.for_me`
**Jasper result:** Unreachable (AMcustom5, Infinite). `[1]` (ASC) was covered in 16 cycles.

| # | Signal | Location | Why traced | Meaning |
|---|---|---|---|---|
| 1 | `TxRingOutPerDirU131H[0].dest.for_me` | `scms_ring.vs` : 1240, 1694 | It is the cover expression | Outgoing DSC packet is for the next stop |
| 2 | `TxRingOutPerDirU131H[0].dest.valid` = `TxRingToNextTileBidValidU131H \| AgtEgrRingArbWonU131H \| TARingArbWonU131H` | `scms_ring.vs` : 1239 | `for_me` is gated by `valid` (`TX_USE_SPLIT_MUX = 0`) | Only three possible packet sources |
| 3 | `AgtEgrRingArbWonU131H[0]` | `scms_ring.vs` / `tx_ring_arbctl` | Source A: our agent | Agent packet won the slot. Never happens on IVGO; same chain as cover 3 |
| 4 | `TARingArbWonU131H[0]`, `SCMS_BLOCK_PRESENT[SCRS][SCMS_IVGO_TA_PRESENT]` | `scms_pld.v` : 390 | Source B: our TA; first check whether a TA exists | TA bits are 0 for SCRS, so there is no TA |
| 5 | `TxRingOutDataMoverOnlyPerDirU131H` ← `CringOutDatU131H` | `scms_ring.vs` : 1228 | Where the outgoing packet and its `for_me` come from | Data-mover ring output |
| 6 | `CringOutDatUnnnH = TxRingToNextTileBidValid ? TxRingDataNextTile : Agt/Ta` | `scms_tx_data_mover_mux.vs` : 141, 165 | Mux that picks the outgoing packet | Pass-through wins when present |
| 7 | `TxRingToNextTileBidValidU131H[0]` = `in.valid && !in.for_me` | `scms_tx_ring_coloc_data_mover.vs` : 140 | Source C: pass-through select | Incoming packet not for us, so forward it |
| 8 | `CringInRecalcForNextTileU131H[0].dest.for_me` = `(this_leg_txmesh_id == NeighborTxIdPerDirUnnnH[0])` | `scms_tx_ring_coloc_data_mover.vs` : 131 | How a pass-through packet's `for_me` is computed | Packet's destination equals the next stop |
| 9 | `NeighborTxIdPerDirUnnnH = {asc_id, dsc_id}` | `scms_ring.vs` : 1173 | Right side of the comparison | Index [0] = DSC neighbour |
| 10 | `topology_info_1.txmesh_neighbor_dsc_id` → `strap_txmesh_neighbor_dsc_id == 0` | `scms_pld.v` : 1204; `cr_block_registers.tcl` : 88; `straps.tcl` : 21 | Value of the DSC neighbour | DSC neighbour = ID 0 |
| 11 | `TxRingDataInU131H[0].dest.this_leg_txmesh_id` ← `TxRingInPerDirUnnnH` | `scms_ring.vs` : 1153–1156, 241 | Left side of the comparison | Destination of the incoming packet |
| 12 | `ivgo_mesh_in_tx_pktizer` ← `mesh_tx_dsc/asc_in_iv_go_this_leg_txmesh_id` | `scms_pld.v` : ~5668–5700 | Primary input reached | IVGO ring input destination pins |
| 13 | `CPID_TX_RING_IN_30 / _32` (`IS_IVGO_RING` block): `this_leg_txmesh_id inside {1,2,4,5}` | `tx_ring_in_interface_properties.sv` : ~55–70 (assumed via `pre_fpv.tcl` : 48) | Constraint on the pins | IVGO packets go only to SCRS stops {1, 2, 4, 5} |
| 14 | Jasper log: `V_AND_H_ARBCTL_ASSERTS[1]` precondition covered in 16 cycles | `jg_session_0.log` | Cross-check | ASC neighbour (2) is allowed, which confirms that only ID 0 is blocked |

**Reason for failing:**
On the DSC side, `for_me` = 1 needs an outgoing packet addressed to the DSC neighbour, ID 0. Our agent never sends on IVGO, and SCRS has no TA, so only pass-through packets remain. The IVGO input assumptions allow those packets to be addressed only to SCRS stops {1, 2, 4, 5}, never 0. The DSC `for_me` is therefore always 0 and the cover can never be hit. The ASC copy works because its neighbour, ID 2, is an allowed destination. This is not a bug. **Fix:** waive only the `[0]` cover, and confirm with the designer that IVGO never sends to SCMS-IO stop 0 through this stop.

---

## Summary

| # | Cover | Jasper status | Blocking point | Fix |
|---|---|---|---|---|
| 1 | IVGO `p7_arbiter_fairness_check:precondition1` | Unreachable | IVGO add-port valid assumed 0 | Waive |
| 2 | `AR_Common_FifoN_WriteOnFull_Impl:precondition1` | Bounded (structurally unreachable) | `MERGE_131H_INTO_130H = 1` keeps FIFO occupancy ≤ 1 | Helper assertion, then waive |
| 3 | IVGO `R_ValidBid_NoRingBlocks_AgtEgrMustArbWon:precondition1` | Unreachable | IVGO add-port valid assumed 0 | Waive |
| 4 | IVGO `AR_Tx_CringOutForMe_NotValid:precondition1` `[0]` | Unreachable | IVGO destinations {1, 2, 4, 5} ≠ DSC neighbour 0; no agent or TA traffic | Waive `[0]` only |
