# Stakeholder Register — Project SkyBridge: Teleport Platform Migration

> **PMP concept — Stakeholder register & power/interest grid (Initiating / Planning).** Stakeholders are anyone who can affect, be affected by, or perceive themselves to be affected by the project. The register records their interest, their influence, and how the project will engage them. Classifying by **power** (ability to affect the project) and **interest** (how much they care) gives the classic four engagement postures: *manage closely*, *keep satisfied*, *keep informed*, and *monitor*.

---

| Field | Detail |
|---|---|
| Project | Project SkyBridge — Teleport Platform Migration |
| Project Manager | Mohammad Monirul Islam |
| Version | 1.0 — 30 January 2026; reviewed weekly at the project meeting |

## Register

| # | Stakeholder | Role / interest | Power | Interest | Classification | Engagement strategy |
|---|---|---|---|---|---|---|
| S1 | Director, Ground Systems Operations | **Sponsor.** Owns the business case, budget and Go/No-Go decision | High | High | Manage closely | Weekly 1:1 with PM; milestone gate reviews; immediate escalation of any risk scored ≥ 15 or any threat to the 15 March cutover |
| S2 | VP Service Delivery | Owns customer SLAs; agreed the legacy-platform launch freeze from 1 February 2026 | High | High | Manage closely | Member of the change control board; consulted on all customer-impacting decisions; monthly steering update |
| S3 | NOC Manager | Team must operate the new platform after handover; owns hypercare | Medium | High | Manage closely | Involved from design review onward (not just at handover); owns WBS 2.3.3 and 5.1; training plan agreed by M3 |
| S4 | Key broadcast customer (account team) | Largest revenue service on the platform; has the 6–9 March event blackout | High | High | Manage closely | Window negotiation via Customer Success from January; named contact in the cutover bridge; per-service sign-off at validation |
| S5 | Enterprise customer accounts (×6) | Services migrated in Wave 2; need window approvals | Medium | High | Keep informed / manage closely at cutover | Written notification 4 weeks and 1 week before the window; single point of contact (Customer Success Manager); validation call per service |
| S6 | Platform vendor — account & support teams | Supplies platform, design review and cutover support engineer | High | Medium | Keep satisfied | Contract milestones tied to M2/M4; named support engineer contractually confirmed for 14–15 March (mitigates Risk R-02); weekly vendor call during build |
| S7 | Teleport RF engineering team | RF plant is retained but interfaces with the new platform; on call during cutover | Medium | Medium | Keep informed | Consulted on design; cutover runbook shared 2 weeks ahead; RF Engineer is R on cutover execution in the RACI |
| S8 | Teleport network engineering team | Builds and configures the new platform | Medium | High | Manage closely | Daily stand-up during build and testing; owns WBS 2.3 and 3.2 |
| S9 | Finance / Procurement Officer | Contract award, purchase orders, budget tracking against ¥48,000,000 | Medium | Low | Keep satisfied | Monthly cost report; contingency drawdown only with Sponsor approval (Finance consulted) |
| S10 | Site facilities & safety officer | Rack/power work on site; safety compliance for installation work | Low | Medium | Monitor | Notified of installation schedule; safety permits arranged through standard site process |
| S11 | End users of internal/test services | Wave 1 pilot services; early proof of the migration method | Low | Low | Monitor | Notified by email before the Wave 1 window (28 Feb – 1 Mar 2026); feedback collected as pilot lessons |

## Engagement notes

- **The register is a living document.** It was reviewed at every weekly project meeting; the only change during execution was S4 (broadcast customer) moving from "keep informed" to "manage closely" once the event blackout was confirmed — the change that ultimately moved the cutover date (CR-002).
- **Uncovering hidden stakeholders early matters:** the site safety officer (S10) was identified during planning, not during installation week — a small example of why the register is built in Initiating, not improvised later.
- Stakeholder engagement is executed through the `communications-plan.md`; accountability for each relationship sits in the `raci-chart.md`.
