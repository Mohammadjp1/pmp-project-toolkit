# Change Log — Project SkyBridge: Teleport Platform Migration

> **PMP concept — Integrated change control (Monitoring & Controlling).** A baseline is only meaningful if changes to it are deliberate. Every change request is logged, impact-assessed against scope, schedule, cost and risk, and given a recorded disposition — approved, rejected or deferred — by the authority level the impact requires. The log is also the project's memory: months later, it explains why the plan no longer matches the original baseline, and who agreed that it shouldn't.

---

| Field | Detail |
|---|---|
| Project | Project SkyBridge — Teleport Platform Migration |
| Project Manager | Mohammad Monirul Islam |
| Approval authority | PM: no baseline impact · Sponsor: any impact on milestones, budget or acceptance criteria |

## Change requests

| ID | Date raised | Raised by | Description | Impact assessment | Disposition |
|---|---|---|---|---|---|
| CR-001 | 9 February 2026 | Technical Lead | **Add a second, redundant HPA** to the new platform chain (1+1 configuration) instead of re-using the single existing unit as planned | Cost: +¥2,100,000 (within contingency, Sponsor approval required). Schedule: none — installation fits inside the build window (WBS 2.3.1). Risk: materially reduces R-03 (spare HPA) and removes a single point of failure the business case already criticised. Scope: within the charter objective of a supportable, resilient platform | **APPROVED** by Sponsor, 11 February 2026. Funded from contingency (¥4,000,000 → ¥1,900,000 remaining). WBS 2.3.1 and design baseline updated |
| CR-002 | 20 February 2026 | Customer Success Manager (for the key broadcast customer) | **Move the Wave 2 cutover** from the planned 7–8 March window to **14–15 March 2026**, because the customer's major live broadcast event blackout (6–9 March) overlaps final preparation and the customer requires its engineering freeze to start 5 March | Schedule: M4 moves 8 March → 15 March 2026; absorbed by the buffer after M3 (6 March) — M5 and M6 unchanged. Cost: +¥180,000 additional vendor support-day charge. Risk: reduces R-06 (customer approval) substantially; slightly increases exposure to R-01 (weather) — accepted, backup window 28–29 March retained | **APPROVED** by Sponsor, 23 February 2026. Milestone baseline v1.1 issued; customer notifications re-issued per communications plan |
| CR-003 | 27 February 2026 | VP Service Delivery | **Add the legacy SCPC service to project scope** (migrate it with everything else instead of leaving it on the legacy platform) | Scope: adds a service type the new platform supports only via an optional module. Cost: +¥3,400,000 module + licence — exceeds remaining contingency after CR-001. Schedule: module lead time 8 weeks — would break M4 (15 March) and force a second cutover window. Risk: couples an unplanned procurement to the critical path | **REJECTED / DEFERRED** by Sponsor, 2 March 2026. Service stays on the legacy platform under a documented risk acceptance; recommended as a standalone Phase 2 project after SkyBridge closure. Recorded as an explicit exclusion in the scope statement |

## Change control notes

- **No silent changes:** the three entries above are the complete set of baseline changes for the project. Everything else delivered matches the 30 January 2026 baselines.
- **Contingency tracking:** approved drawdowns — CR-001 ¥2,100,000; CR-002 ¥180,000; expedited shipping under R-12 ¥650,000 — total ¥2,930,000 of the ¥4,000,000 reserve, leaving ¥1,070,000 unspent at closure.
- Final project cost: **¥46,930,000** against the ¥48,000,000 approved budget — base spend of ¥44,000,000 (platform ¥30,000,000 + vendor services ¥8,000,000 + internal labour ¥6,000,000) plus ¥2,930,000 of contingency drawn, leaving ¥1,070,000 of the budget unspent.
- Each approved change updated the affected baselines (WBS, schedule, risk register) in the same week — a change that exists only in the log but not in the baselines is not under control.
