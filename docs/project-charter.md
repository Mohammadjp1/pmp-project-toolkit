# Project Charter — Project SkyBridge: Teleport Platform Migration

> **PMP concept — Project Charter (Initiating).** The charter is the document that formally authorises a project. It gives the project manager the authority to apply organisational resources, states the business reason for doing the work, and fixes the high-level scope, budget, milestones and success criteria that all later planning baselines trace back to. If a later dispute starts with "who agreed to this?", the charter is the answer.

---

| Field | Detail |
|---|---|
| Project name | Project SkyBridge — Teleport Platform Migration |
| Organisation | Tokyo Teleport, Ground Systems Operations |
| Sponsor | Director, Ground Systems Operations |
| Project Manager | Mohammad Monirul Islam, Senior Satellite Network Engineer |
| Charter date | 12 January 2026 |
| Charter approved | 16 January 2026 (Milestone M1) |
| Planned project duration | 5 January 2026 – 10 April 2026 |

## 1. Business case

The teleport's legacy baseband platform is end-of-support: the vendor has ended spare-part production, firmware updates ceased in 2025, and two of the platform's modem cards failed in the last 12 months with replacements sourced second-hand. Every customer service at the teleport rides on this platform. A single unrecoverable platform failure would take all services off air simultaneously, breaching SLAs with broadcast and enterprise customers and exposing the company to service credits and churn.

Migrating to the new IP-based platform:

- Restores full vendor support and a 10-year spare-part horizon.
- Cuts platform power consumption by an estimated 30% (rack consolidation from 14 racks to 8).
- Enables capacity features customers are already requesting (higher-order modulation, ACM) that the legacy platform cannot support.
- Removes a single point of failure by introducing 1+1 redundancy on the baseband chain.

## 2. Project objectives

1. Migrate **100% of live customer services** from the legacy platform to the new IP-based platform.
2. Achieve the migration with **zero customer-visible downtime** — all cutovers inside agreed maintenance windows using parallel running and make-before-break switching.
3. Complete cutover by **15 March 2026** and hand over to the NOC by **27 March 2026**.
4. Stay within the approved budget of **¥48,000,000**.
5. Leave the service fully supportable: documentation, monitoring integration and NOC training complete at handover.

## 3. Scope

**In scope**

- Design, procurement, build and configuration of the new IP-based baseband platform at the Tokyo Teleport.
- Parallel running of old and new platforms, acceptance testing, and a full rollback rehearsal.
- Migration of all live customer services in two waves (internal/test services, then commercial services).
- Monitoring/NMS integration, documentation, and NOC operator training.
- Two weeks of hypercare after cutover, then formal handover to the NOC.

**Out of scope** (see the Scope Statement for the full exclusion list)

- Antenna, RF chain (HPA/LNB) and up/down-converter replacement — existing RF plant is retained.
- Customer-premises equipment changes.
- Migration of the one legacy SCPC service (deferred to a Phase 2 project — see Change Log CR-003).

## 4. Success criteria

| # | Criterion | Measure |
|---|---|---|
| 1 | Zero customer-visible downtime | No service interruption outside agreed maintenance windows; no SLA breach attributable to the migration |
| 2 | All services migrated | 100% of the service inventory signed off by Customer Success after Wave 2 validation |
| 3 | Performance maintained or improved | Post-migration Es/No and link margins ≥ pre-migration baseline for every service |
| 4 | On schedule | Cutover complete by 15 March 2026; closure by 10 April 2026 |
| 5 | On budget | Final cost ≤ ¥48,000,000 including contingency drawdown |
| 6 | Supportable handover | NOC accepts handover with documentation and training complete (Milestone M5) |

## 5. High-level milestones

| ID | Milestone | Date |
|---|---|---|
| M1 | Charter approved — project authorised | 16 January 2026 |
| M2 | Design and platform build complete | 20 February 2026 |
| M3 | Parallel run and testing complete (incl. rollback rehearsal) | 6 March 2026 |
| M4 | Service cutover complete — all services live on the new platform | 15 March 2026 (charter deadline; executed in the 14–15 March window — see Change Log CR-002) |
| M5 | Hypercare complete — handover to NOC accepted | 27 March 2026 |
| M6 | Project closure and lessons learned approved | 10 April 2026 |

## 6. Budget (high level)

| Category | Amount (¥) |
|---|---|
| New platform hardware and software licences | 30,000,000 |
| Vendor professional services (design review, cutover support) | 8,000,000 |
| Internal labour and overtime (maintenance windows) | 6,000,000 |
| Contingency reserve (PM-controlled, sponsor approval to draw) | 4,000,000 |
| **Total approved budget** | **48,000,000** |

## 7. Key stakeholders (summary)

Sponsor (Director, Ground Systems Operations); VP Service Delivery; NOC Manager; Customer Success Manager and key broadcast/enterprise customer accounts; platform vendor (account and support teams); teleport RF and network engineering teams; Finance/Procurement. Full analysis in `stakeholder-register.md`.

## 8. Assumptions

- The existing RF plant (antennas, HPAs, LNBs) remains serviceable for the project duration; a spare HPA is available on site (verified at planning — see Risk R-03).
- Customers will agree maintenance windows with at least 4 weeks' notice.
- The vendor can provide a named support engineer for the cutover weekend (contractual commitment to be confirmed in planning — see Risk R-02).
- No new customer service launches are scheduled on the legacy platform after 1 February 2026 (launch freeze agreed with Service Delivery).

## 9. Constraints

- Cutovers only inside weekend maintenance windows (Sat 23:00 – Sun 06:00 JST) agreed with customers.
- A customer event blackout (major live broadcast event) applies 6–9 March 2026 — no cutover activity in that period.
- Work must comply with site safety rules and Japanese radio regulations; no change to licensed transmission parameters.
- Fixed budget ceiling of ¥48,000,000; contingency drawdown requires sponsor approval.

## 10. High-level risks (summary)

Rain fade during the cutover window, single-threaded vendor support, spare HPA availability, and rollback exceeding the maintenance window are the top initial risks. Full quantified register in `risk-register.md`.

## 11. Approval

| Role | Name / Title | Decision |
|---|---|---|
| Sponsor | Director, Ground Systems Operations | Approved — 16 January 2026 |
| Project Manager | Mohammad Monirul Islam | Accepted — 16 January 2026 |
