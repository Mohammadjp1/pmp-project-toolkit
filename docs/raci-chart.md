# RACI Chart — Project SkyBridge: Teleport Platform Migration

> **PMP concept — RACI / Responsibility Assignment Matrix (Planning).** For every key activity, RACI records who does the work (**R**esponsible), who owns the outcome and signs it off (**A**ccountable — exactly one per activity), who must be asked before the decision (**C**onsulted), and who is told afterwards (**I**nformed). Most project friction is not technical; it is two people each assuming the other was accountable. This chart removes that ambiguity before it costs a maintenance window.

---

| Field | Detail |
|---|---|
| Project | Project SkyBridge — Teleport Platform Migration |
| Version | 1.0 — baselined 30 January 2026 |

## Roles

| Abbreviation | Role |
|---|---|
| SP | Sponsor — Director, Ground Systems Operations |
| PM | Project Manager — Mohammad Monirul Islam |
| TL | Technical Lead — Satellite Systems Engineering |
| RF | RF Engineer — Teleport RF Systems |
| NE | Network Engineer — Baseband & IP Platforms |
| NOC | NOC Manager |
| VL | Vendor Lead — Platform Vendor Support |
| CSM | Customer Success Manager |
| FIN | Finance / Procurement Officer |

## RACI matrix

| Activity | SP | PM | TL | RF | NE | NOC | VL | CSM | FIN |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Approve project charter | **A** | R | C | – | – | C | – | C | C |
| Approve scope baseline & scope changes (major) | **A** | R | C | – | – | C | – | C | I |
| Platform design (HLD / detailed design) | I | C | **A** | C | R | C | R | – | – |
| Vendor selection & contract award | I | C | C | – | – | – | – | – | **A**/R |
| Equipment procurement & delivery tracking | – | **A** | C | – | – | – | R | – | R |
| Platform build & configuration | – | I | **A** | C | R | C | C | – | – |
| NMS / monitoring integration | – | I | C | – | R | **A** | C | – | – |
| Acceptance testing & rollback rehearsal | I | **A** | R | R | R | C | C | – | – |
| Customer window negotiation & notifications | – | **A** | C | – | – | I | – | R | – |
| Go/No-Go decision for cutover (13 March 2026) | **A** | R | C | C | C | C | C | C | – |
| Wave 2 cutover execution (14–15 March 2026) | I | **A** | R | R | R | R | R | I | – |
| Rollback decision during cutover | I | **A** | R | C | R | C | C | I | – |
| Post-migration validation & customer sign-off | – | C | R | C | R | C | – | **A**/R | – |
| Hypercare & incident handling (16–27 March 2026) | I | C | C | R | R | **A**/R | C | I | – |
| NOC training & documentation handover | – | C | R | – | C | **A** | – | – | – |
| Contingency drawdown approval | **A** | R | C | – | – | – | – | – | C |
| Project closure & lessons learned approval | **A** | R | C | – | – | C | – | C | I |

## Rules applied

1. **Exactly one A per activity.** Where two roles appear as "A/R", that role is both accountable and does the work — accountability is still single.
2. **The PM is accountable for the cutover as an event; the Technical Lead is accountable for the design as a product.** This split is deliberate: schedule and customer risk sit with the PM, technical integrity sits with the TL, and the Go/No-Go is the Sponsor's decision on the PM's recommendation.
3. **Rollback authority is pre-delegated.** During the cutover window the PM can order a rollback without waking the Sponsor — the decision criteria (time remaining in window, services validated) are agreed at the Go/No-Go review. The Sponsor is informed immediately after.
