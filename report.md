# 🛰️ NWP Mesh – Formal Verification Sign-off Report

> **In one line:** we put the NWP mesh model through three increasingly strict rounds of formal checking (safety, liveness and covers). They found real bugs in anti-starvation, credit return and buffer sizing, and all of them are now fixed in the model.

| | |
|---|---|
| 🎯 **Scope** | D1, D2 and D3 domains: SCMS / SCRS / bufferless CRS nodes, TGR, TA, CSB, egress, ASF and InjAS anti-starvation |
| 🛠️ **Tool** | JasperGold |
| ✅ **Bugs found** | All fixed in the model |
| 📏 **Buffer sizing** | Every credit-fed FIFO depth is now calculated from the credit budget, not guessed |
| ⏳ **Before final closure** | Full regression re-run on the complete fix set (see Section 8) |

**Contents:** 1 Approach · 2 Safety · 3 Liveness · 4 Covers · 5 D1 col0 credit spotlight · 6 Who caught what · 7 Takeaways · 8 Open items

---

## 🧭 1. How we hunted the bugs

Each round used a stronger kind of check and found bugs the previous round could not see.

```mermaid
flowchart LR
    A["🛡️ Round 1<br/>Safety checks<br/><i>Is anything stuck too long?</i>"] --> B["🔁 Round 2<br/>Liveness checks<br/><i>Does every message eventually leave?</i>"]
    B --> C["🔍 Round 3<br/>Covers & probes<br/><i>Are the checks real? Is the suspected bug real?</i>"]
    C --> D["📐 Depth analysis<br/><i>Is every FIFO deep enough?</i>"]
```

| Round | What we enabled | What it is good at |
|-------|-----------------|--------------------|
| 🛡️ **Safety** | A forward-progress checker on the egress, TA, TGR and CSB. It follows one marked message and fails if the message waits longer than a set limit. | Finds starvation, lost messages and credit leaks quickly |
| 🔁 **Liveness** | "The message eventually leaves" checks on the TA and TGR, plus a separate check on **every slot of every egress FIFO** | Finds messages that are never delivered, however long you wait, and shows exactly which destination is stuck |
| 🔍 **Covers** | Reachability covers on the TA, TGR and CSB, plus targeted **probe covers** on the D1 column 0 TA/CSB credit loop | Proves the checks are not passing for free, confirms suspected bugs before any fix, and exposes checker mistakes |
| 📐 **Depth analysis** | A map of every FIFO: how many there are, how deep they are, what they hold and which are never used | Makes sure no buffer can overflow |

> 💡 **How the safety limit was chosen.** One message needs about 9 cycles to leave an egress, including the full anti-starvation handshake (token, acknowledge, reserved empty slot). In the D1 worst case the marked message waits behind the TA backlog, the egress backlog and every agent starving once, which is about 90 cycles. So the safety checks were run with limits from 100 to 120 cycles.

---

## 🛡️ 2. Round 1 – Safety checks

The safety version was enabled first. It found **most of the InjAS (anti-starvation) problems**, plus several credit and buffer bugs.

### ⚙️ Anti-starvation on the rings

| Bug | What went wrong | Fix |
|-----|-----------------|-----|
| **No bubble logic in D1** | D1 had no reserved-empty-slot mechanism at all, which was a gap left over from the DMR topology. A starved node could never be served. | The D2 mechanism was reused in D1 |
| **Reserved slot early and from the wrong row** | The empty slot arrived one cycle before its acknowledge and came from the wrong row, so the edge agent kept using it. | The slot now trails the acknowledge by two cycles, as the spec requires |
| **Starved node gave its slot away** | The starved node passed the acknowledge, and with it its own reserved slot, on to the next node. | The starved node now keeps its slot |
| **Token lost at the ring edges** | A reservation request from either edge node was dropped. Nobody acknowledged it, so the token was lost for good. | Fixed for both edges on every ring |
| **Collocated traffic hid ring starvation** | One starvation counter served two paths. Progress on the collocated path reset it, so a TA starving on the vertical ring was never helped. | The counter resets only when nothing is starving |
| **TA vs egress priority** | Priority flipped on a request instead of after a real win. | It now flips only after a ring win, and new assertions check that the loser of one round wins the next |

### 💳 Credits and buffering

| Bug | What went wrong | Fix |
|-----|-----------------|-----|
| **D2 CSB overflow** | The D2 CSB FIFO was half the size its credits allow, so it overflowed and lost a message. | Depth is now calculated from the credit budget |
| **Credits returned twice** | The CSB, TGR and TA could return the same credits twice. The egresses were over-credited and the CSB overflowed. | A row can no longer request a new return in the same cycle its previous one is accepted |
| **ASF credit count wrapped** | The ASF credit return used the previous cycle's value, so the count wrapped around and the return got stuck on. | Fixed |
| **TA sent a message twice** | When the TA popped and was granted in the same cycle, it sent the same message twice and lost the next one. | Fixed |

### 🧱 Basic FIFO and TGR problems

- **FIFO wrap-around was wrong**, so messages were overwritten.
- **No writes at depth 2.** After the egress depth was reduced to 2, a size calculation became zero, so the FIFO was never written.
- **TGR source/sink mismatch.** A message could come from one agent and leave through the other, which is illegal.

---

## 🔁 3. Round 2 – Liveness checks

> ⚠️ **Why safety was not enough:** the safety check treats a block waiting for credit as *stalled*, not *stuck*. If credits never come back, the safety check stays quiet.

To close that gap, we enabled a **liveness check for every index of every egress FIFO**, together with "eventually leaves" checks on the TA and TGR. That brought out the credit-path bugs:

| Bug | What went wrong |
|-----|-----------------|
| 🔀 **Credits sent to the wrong block** | The CSB and TGR sent every credit return to the TA, with zero credits. The egresses never got their credits back. |
| 🚧 **SCRS took a passing message** | If the local egress won the CSB at the same moment a message was passing on the ring, the SCRS accepted the passing message and lost it. Seen in both ring directions. |
| 🧭 **ASFs looked at the wrong column** | Every ASF assumed it served column 0 (D1) or column 5 (D3), which was true only in the old topology. D1 column 1 and D3 column 6 never got ASF credits back, so their egresses stalled. |
| 🪣 **TGR collocated FIFO overflow at D1 column 0** | The FIFO was too small for its credits. The overflow dropped the egress's own message, so its credit never came back. |

All four are fixed.

---

## 🔍 4. Round 3 – Cover points

The covers checked the checkers, and they also exposed real bugs.

| Finding | Type | Outcome |
|---------|------|---------|
| Some TA covers needed a second copy of the unique marked message; others sat on the TA port that never receives turned traffic on a folded horizontal ring | 🧪 Checker mistake | Corrected |
| **D2 TA credits never came back.** Returns were addressed to the wrong hop, and the TA ignored returns from a TGR, so each D2 TA was blocked for good after two messages per hop | 🐞 Design bug | Fixed |
| **D2 egress skipped credit checks.** The D1/D3 rule "rows 0 and 3 are bufferless" was also applied in D2, where those hops have real FIFOs | 🐞 Design bug | Fixed |
| **Undriven TGR signal.** A TGR "FIFO full" signal was never driven, so the tool could set it freely and some covers were hit in about 5 cycles without real congestion | 🐞 Model bug | Tied off; TGR depths now calculated per instance |
| **TGR depth mismatch.** Collocated and per-column TGR FIFOs shared one depth, although their credit pools differ | 📐 Sizing | A separate collocated depth was added |
| Some TGR "buffer full" covers can never be hit at any depth, because the FIFO drains while it fills | 📝 Analysis | Documented; covers limited or removed |
| **D1 column 0 TA credit loss** | 🐞 Design bug | See the spotlight below 👇 |

---

## 🔦 5. Spotlight: D1 column 0 – the missing credits

**Setting.** The D1 column 0 TA turns traffic from D2 onto the D1 vertical ring, towards rows 0, 2 and 3. Its credit logic was written as if every destination row had a TGR. In reality:

```mermaid
flowchart LR
    TA["D1 col0 TA<br/>(row 1)"] -->|messages| R2["Row 2: CSB"]
    TA -->|messages| R0["Row 0: bufferless CRS"]
    TA -->|messages| R3["Row 3: bufferless CRS"]
    R2 -. "credits returned to the wrong row,<br/>then ignored by the TA ❌" .-> TA
    R0 -. "never returns credits ❌" .-> TA
    R3 -. "never returns credits ❌" .-> TA
```

**Why the other checks missed it.** A TA with no credit is treated as *waiting*, not *stuck*, so the safety check never fired.

**How we proved it.** Before changing any design code, we added **probe covers** on the D1 column 0 TA:

| Probe cover | Result before fix | What it told us |
|-------------|:-----------------:|-----------------|
| CSB credit return reaches the TA | ✅ Hit | Returns arrive but are thrown away |
| Any TGR credit return reaches the TA | ⛔ Never possible | The only kind of return the TA counted can never happen |
| Credit for a row runs out | ✅ Hit (rows 0, 2, 3) | Every row can use up its credits |
| Message waiting with no credit | ✅ Hit (rows 0, 2, 3) | A message can get stuck |
| Credit recovers after running out | ⛔ Never possible | **Credits never come back, so the TA is blocked for good** |

**The fix.**
- 🔧 The TA now counts CSB returns for row 2.
- 🔧 The CSB addresses its return to the TA's own row.
- 🔧 Rows 0 and 3 are treated as always available, the same way the egresses already handle bufferless rows.

**Expected result.** The "credit recovers" cover becomes reachable, the TA "credit returned" cover is re-enabled, and the D1 column 0 TA liveness check should pass.

---

## 🗺️ 6. Which check caught which bug

| Check | Kinds of bugs it caught |
|-------|-------------------------|
| 🛡️ **Safety** | Anti-starvation bubble, token and acknowledge bugs · starvation hidden by collocated traffic · TA/egress priority · CSB overflow · credits returned twice · ASF credit-count wrap · TA sending a message twice · basic FIFO bugs |
| 🔁 **Liveness** (per egress FIFO slot, TA, TGR) | Credits sent to the wrong block · SCRS dropping passing messages · ASF column mapping · TGR collocated FIFO overflow |
| 🔍 **Covers & probes** | Checker mistakes · D2 TA credit loss · D2 credit-check bypass · undriven TGR signal · TGR depth mismatch · D1 column 0 CSB → TA credit loss |
| 📐 **Depth analysis** | Depth rules for every TGR, TA, CSB and egress FIFO · unused FIFOs in D1 column 1 and D3 columns 5 and 6 |

---

## 💡 7. Key takeaways for the mesh

> **1. Buffers that can't say "wait" must hold every credit.**
> The egress is the only block that can push back on its sender, so its small depth of 2 is safe. The TGR, CSB and TA accept everything that arrives, so each of their FIFOs must hold every credit that can target it. All of these depths are now calculated from the credit parameters.

> **2. A credit must go back to whoever spent it.**
> Most of the credit bugs were returns sent to the wrong row, hop or block type.

> **3. Anti-starvation breaks at the edges and under mixed traffic.**
> Most InjAS bugs were at ring edges, or were cases where traffic on one path hid starvation on another.

> **4. There is hardware that never gets used.**
> TA and egress FIFOs in D1 column 1 and D3 columns 5 and 6, plus some TGR per-column FIFOs, are never written. They are candidates for removal.

---

## ⏳ 8. Open items at sign-off

| | Item | Is it a bug? | Action |
|---|------|--------------|--------|
| 1 | **Final regression re-run** on the full set of fixes | – | Run and confirm the results |
| 2 | **Reserved slot can go to the other requester.** When InjAS reserves a slot for a starving egress, the TA at the same node can take it. The priority then flips and the egress wins the next reserved slot. | ❌ No message is lost. It adds one extra round (about 9 cycles), which should still fit within the 100–120 cycle limit. | Confirm with the spec owner whether the slot must go only to the requester that starved |
| 3 | **D1 column 0 TGR collocated "full" covers** can never be hit, because the FIFO drains while it fills | ❌ Cover limitation | Restrict or remove these covers; the depth stays because the credits allow it |
| 4 | **Middle horizontal-ring columns.** A TA there would only receive turned traffic on the port that rejects it | ⚠️ Latent. Only edge TAs are used today | Revisit if the topology changes |
| 5 | **FIFO overflow assertions** are switched off on purpose | – | An undersized FIFO shows up only indirectly, through the liveness checks |

---

<details>
<summary>📚 <b>Where to find the details</b> (click to expand)</summary>

- **Full debug log:** every failure with its trace, root cause and code change – `FV_failure_debug_log.md`
- **One paragraph per fix:** `FV_fix_summary_all.md`
- **File and line change table:** `FV_change_table.md`
- **Early safety-checker findings (InjAS, FIFO, TGR, TA):** `docs/safety_checker_debug_issues.md`

</details>
