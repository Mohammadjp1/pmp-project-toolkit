# Work Breakdown Structure — Project SkyBridge: Teleport Platform Migration

> **PMP concept — Work Breakdown Structure (Planning).** The WBS decomposes the total project scope into smaller, manageable work packages — deliverable-oriented, not a task list. The rule is 100%: the WBS includes all of the work in the scope statement, and nothing outside it. Each work package has one accountable owner and a duration estimate, which is what makes schedule and cost control possible. The same structure is provided in machine-readable form in `wbs.csv`.

---

| Field | Detail |
|---|---|
| Project | Project SkyBridge — Teleport Platform Migration |
| Project Manager | Mohammad Monirul Islam |
| Baseline date | 30 January 2026 |
| Duration unit | Working days (elapsed durations for multi-week packages noted in the schedule) |

## WBS

### 1.0 Project Management
| ID | Work package | Owner | Duration (days) |
|---|---|---|---|
| 1.1 | Initiation and charter approval | Project Manager | 9 |
| 1.2 | Planning, baselines and governance setup | Project Manager | 14 |
| 1.3 | Monitoring, reporting and project closure | Project Manager | 48 |

### 2.0 Platform Design and Build
| ID | Work package | Owner | Duration (days) |
|---|---|---|---|
| 2.1 | Requirements and design | Technical Lead | 15 |
| 2.1.1 | Requirements capture and service inventory freeze | Technical Lead | 5 |
| 2.1.2 | High-level design (HLD) | Technical Lead | 5 |
| 2.1.3 | Detailed design and bill of materials | Technical Lead | 5 |
| 2.2 | Procurement | Procurement Officer | 20 |
| 2.2.1 | Vendor selection and contract award | Procurement Officer | 10 |
| 2.2.2 | Purchase orders, delivery and goods-in inspection | Procurement Officer | 10 |
| 2.3 | Platform build | Network Engineer | 15 |
| 2.3.1 | Rack, power and cabling installation | Network Engineer | 5 |
| 2.3.2 | Baseband and IP platform configuration | Network Engineer | 7 |
| 2.3.3 | Monitoring (NMS) integration and alarm testing | NOC Manager | 3 |

### 3.0 Migration Preparation
| ID | Work package | Owner | Duration (days) |
|---|---|---|---|
| 3.1 | Service inventory validation and migration mapping | Technical Lead | 5 |
| 3.2 | Parallel run setup (old and new platforms side by side) | Network Engineer | 5 |
| 3.3 | Testing | Technical Lead | 10 |
| 3.3.1 | Site acceptance tests (SAT) | Technical Lead | 4 |
| 3.3.2 | Failover test and rollback rehearsal | Technical Lead | 3 |
| 3.3.3 | Test evidence pack and defect closure | Project Manager | 3 |
| 3.4 | Customer communications and window approvals | Customer Success Manager | 10 |

### 4.0 Cutover and Migration
| ID | Work package | Owner | Duration (days) |
|---|---|---|---|
| 4.1 | Pre-cutover readiness review and Go/No-Go decision (13 March 2026) | Project Manager | 1 |
| 4.2 | Service migration waves | Technical Lead | 2 |
| 4.2.1 | Wave 1 — internal and test services (pilot window: 28 February – 1 March 2026, during parallel run)* | Technical Lead | 1 |
| 4.2.2 | Wave 2 — all commercial customer services (window: 14–15 March 2026) | Technical Lead | 1 |
| 4.3 | Post-migration validation and customer sign-off | Customer Success Manager | 2 |

\* Wave 1 pilot migration of internal/test services was executed during the parallel-run period as a proof of the migration method; Wave 2 in the cutover window carries all commercial services. See `schedule-milestones.md`.

### 5.0 Hypercare and Handover
| ID | Work package | Owner | Duration (days) |
|---|---|---|---|
| 5.1 | Hypercare support (16–27 March 2026, enhanced monitoring and daily checks) | NOC Manager | 10 |
| 5.2 | As-built documentation and NOC training | Technical Lead | 8 |
| 5.3 | Handover to NOC and project closure (lessons learned, final report) | Project Manager | 10 |

## Control notes

- **100% rule check:** every deliverable D1–D8 in the scope statement maps to at least one work package (D1→2.1, D2→2.3, D3→2.3.3, D4→3.3, D5→4.2/4.3, D6→5.2, D7→5.2, D8→5.3). Nothing in this WBS is outside the scope statement.
- Durations are estimates at the work-package level; the milestone baseline in `schedule-milestones.md` is the controlling schedule document.
- Work package 1.3 runs for the life of the project (level-of-effort).
