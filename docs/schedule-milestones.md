# Schedule and Milestones — Project SkyBridge: Teleport Platform Migration

> **PMP concept — Schedule baseline and critical path (Planning / Monitoring & Controlling).** A milestone schedule fixes the dates the project will be judged against. The critical path is the longest chain of dependent activities — it has zero float, so any slip on it slips the finish date. Managing a project largely means protecting the critical path and watching the milestones that sit on it.

---

| Field | Detail |
|---|---|
| Project | Project SkyBridge — Teleport Platform Migration |
| Project Manager | Mohammad Monirul Islam |
| Baseline date | 30 January 2026 (v1.0); cutover date revised by CR-002 (see `change-log.md`) |

## 1. Phase timeline

| Phase | Dates | Key content |
|---|---|---|
| Initiating | 5 – 16 January 2026 | Charter developed and approved (M1) |
| Planning | 12 – 30 January 2026 | Scope, WBS, schedule, RACI, communications and risk baselines |
| Executing — design & build | 19 January – 20 February 2026 | Design, procurement, platform build (M2) |
| Executing — preparation & testing | 23 February – 6 March 2026 | Parallel run, acceptance tests, rollback rehearsal (M3) |
| Customer blackout | 6 – 9 March 2026 | No migration activity (major live broadcast event) |
| Cutover | 13 – 15 March 2026 | Go/No-Go 13 March; Wave 2 migration window Sat 14 Mar 23:00 – Sun 15 Mar 06:00 JST (M4) |
| Hypercare | 16 – 27 March 2026 | Enhanced monitoring, daily checks, handover (M5) |
| Closing | 30 March – 10 April 2026 | Final report, lessons learned, closure (M6) |

## 2. Milestone baseline

| ID | Milestone | Baseline date | Depends on | Owner | Status control |
|---|---|---|---|---|---|
| M1 | Charter approved — project authorised | 16 January 2026 | Sponsor decision | Sponsor | Charter signed |
| M2 | Design and platform build complete | 20 February 2026 | M1; design approval (D1); equipment delivery (WBS 2.2.2) | Technical Lead | Design review + build checklist signed |
| M3 | Parallel run and testing complete, incl. rollback rehearsal | 6 March 2026 | M2; NMS integration (WBS 2.3.3) | Technical Lead | Test evidence pack (D4) accepted |
| M4 | Service cutover complete — all services live on new platform | 15 March 2026 | M3; Go/No-Go decision 13 March 2026; customer window approvals (WBS 3.4) | Project Manager | Per-service validation sign-off (D5) |
| M5 | Hypercare complete — handover to NOC accepted | 27 March 2026 | M4; documentation and training complete (WBS 5.2) | NOC Manager | Handover certificate (D8) signed |
| M6 | Project closure and lessons learned approved | 10 April 2026 | M5; final cost report within ¥48,000,000 budget | Project Manager / Sponsor | Closure report approved |

## 3. Critical path

**Critical path:** Charter approval (M1) → Detailed design & BOM (2.1.3) → Procurement & delivery (2.2) → Platform build & configuration (2.3.2) → Parallel run & testing incl. rollback rehearsal (3.2–3.3) → Go/No-Go → Wave 2 cutover (M4) → Hypercare exit (M5) → Closure (M6).

Notes:

- **Procurement is the schedule risk on the path.** Baseband equipment delivery (WBS 2.2.2) has the longest lead time and no float: a two-week delivery slip moves M2, compresses testing, and threatens the 15 March cutover. This is tracked as Risk R-09.
- **The cutover date has a hard external edge.** The customer blackout (6–9 March) and the agreed window (14–15 March) mean a missed M4 does not slip by days — it slips to the next acceptable customer window, at least two weeks later. That is why the rollback rehearsal sits on the critical path: an unrehearsed rollback is the most likely cause of a missed window (Risk R-04).
- **Float exists off the path:** documentation drafting (5.2) can start during testing, and NOC training can run in parallel with hypercare, so neither threatens M5 unless left to the final week.
- CR-002 moved the cutover from the originally planned 7–8 March window to 14–15 March (customer blackout) — absorbed by the buffer between M3 (6 March) and the cutover, with no change to M6. See `change-log.md`.
