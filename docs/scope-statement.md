# Scope Statement — Project SkyBridge: Teleport Platform Migration

> **PMP concept — Project Scope Statement (Planning).** Where the charter states scope at a high level, the scope statement defines it precisely: the deliverables, the criteria each deliverable must meet to be accepted, and — just as important — the explicit exclusions. Most scope creep is not malicious; it is the slow addition of "small things" nobody wrote down. The exclusion list is the project's defence.

---

| Field | Detail |
|---|---|
| Project | Project SkyBridge — Teleport Platform Migration |
| Project Manager | Mohammad Monirul Islam |
| Version | 1.0 — baselined 30 January 2026 |
| Traceability | Authorised by the Project Charter dated 12 January 2026 |

## 1. Product scope description

A new IP-based baseband platform installed, configured and carrying 100% of live customer services at the Tokyo Teleport, integrated with the existing RF plant and the teleport NMS, with the legacy platform decommissioned from service (powered down, retained in place for 90 days as an emergency fallback, then removed under a separate facilities task).

## 2. Deliverables and acceptance criteria

| # | Deliverable | Acceptance criteria | Accepted by |
|---|---|---|---|
| D1 | Approved platform design (HLD + detailed design + bill of materials) | Design review passed with vendor and Technical Lead; no open critical comments; BOM matches procurement list | Technical Lead, Vendor Lead |
| D2 | New platform built and configured | Rack, power and cabling per detailed design; baseband and IP configuration matches design baseline; configuration backed up and version-controlled | Technical Lead |
| D3 | Monitoring/NMS integration | All platform alarms visible in the NOC NMS with correct severity mapping; alarm test passed for 100% of alarm points | NOC Manager |
| D4 | Test evidence pack | Site acceptance tests passed; failover test passed; **rollback rehearsal completed within the maintenance window** with timings recorded | Project Manager, NOC Manager |
| D5 | Migrated customer services (Wave 1 + Wave 2) | Every service in the inventory validated post-migration: Es/No and link margin ≥ pre-migration baseline; customer sign-off per service | Customer Success Manager |
| D6 | Documentation set | As-built drawings, configuration records, service inventory updated, operating procedures for the new platform issued | NOC Manager |
| D7 | NOC training | All NOC shift operators completed platform training and passed the internal competency check | NOC Manager |
| D8 | Handover certificate | Hypercare exit criteria met (see Charter success criteria); formal handover signed at Milestone M5, 27 March 2026 | Sponsor, NOC Manager |

## 3. Exclusions (explicitly NOT part of this project)

1. **RF plant replacement** — antennas, HPAs, LNBs and up/down converters are retained as-is. (A failed HPA during the project is handled as an operational incident, not project scope.)
2. **Customer-premises equipment** — no changes at customer sites.
3. **Legacy SCPC service migration** — deferred to a Phase 2 project by Change Request CR-003 (see `change-log.md`). The service remains on the legacy platform under a documented risk acceptance by the Sponsor.
4. **New service launches** — no new customer services are commissioned on either platform by this project; the launch freeze on the legacy platform (from 1 February 2026) is an input, not a deliverable.
5. **Legacy platform physical removal** — power-down and 90-day retention are in scope; physical de-racking after the retention period is a facilities task outside this project.
6. **Software development** — the platform is commercial off-the-shelf; integration is configuration only, no bespoke code.

## 4. Constraints and assumptions (scope-relevant)

- Cutovers only inside agreed weekend maintenance windows (Sat 23:00 – Sun 06:00 JST).
- Customer event blackout 6–9 March 2026 — no migration activity.
- Licensed transmission parameters (frequencies, EIRP, bandwidth) are unchanged; the migration is like-for-like at the RF layer.
- The service inventory frozen at planning (30 January 2026) is the migration baseline; services added after that date are handled by change control.

## 5. Scope change control

Any addition, removal or alteration of the deliverables above requires a change request in `change-log.md`, impact-assessed against schedule, budget and risk, and approved by the Project Manager (minor, no baseline impact) or the Sponsor (any impact on milestones, budget or acceptance criteria) **before** the work is done.
