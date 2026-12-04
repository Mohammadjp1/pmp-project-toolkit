# Communications Plan — Project SkyBridge: Teleport Platform Migration

> **PMP concept — Communications management plan (Planning).** Communication failure is the root cause behind a large share of project failure, so who gets what information, when, in what format, and from whom is planned — not left to habit. On an infrastructure migration the critical audiences are the sponsor (decisions), the team (coordination) and the customers (trust). Each gets a different rhythm and a different channel.

---

| Field | Detail |
|---|---|
| Project | Project SkyBridge — Teleport Platform Migration |
| Project Manager | Mohammad Monirul Islam |
| Version | 1.0 — baselined 30 January 2026 |

## Communication matrix

| # | Audience | Information / purpose | Frequency / timing | Channel | Sender / owner |
|---|---|---|---|---|---|
| C1 | Sponsor (Director, Ground Systems Operations) | Status vs milestones, budget vs ¥48M baseline, top risks, decisions needed | Weekly, Monday 30-min 1:1; plus immediate escalation for any risk ≥ 15 or cutover threat | Meeting + 1-page status report | Project Manager |
| C2 | Steering group (Sponsor, VP Service Delivery, NOC Manager) | Milestone gate reviews at M1–M6; change approvals above PM authority | At each milestone gate | Meeting with decision log | Project Manager |
| C3 | Project team (Technical Lead, RF, Network, NOC rep, Vendor Lead) | Coordination, blockers, test results, runbook readiness | Weekly project meeting (Wed); daily stand-up during build, testing and cutover weeks | Meeting / team chat | Project Manager |
| C4 | Platform vendor | Delivery tracking, design comments, support readiness, named cutover engineer confirmation | Weekly call during build & testing; daily during cutover week | Video call + shared action log | Project Manager / Technical Lead |
| C5 | Broadcast customer (key account) | Migration plan, blackout alignment, window confirmation, cutover-night status, validation sign-off | Planning meetings Jan–Feb; written notice 4 weeks & 1 week before window; live updates during the window | Email + cutover bridge (voice) | Customer Success Manager |
| C6 | Enterprise customer accounts (×6) | Window notification, what to expect (no visible impact), validation confirmation | Written notice 4 weeks & 1 week before 14–15 March window; confirmation after validation | Email via Customer Success | Customer Success Manager |
| C7 | NOC shift teams | Platform changes, alarm behaviour differences, hypercare procedures, training schedule | Briefing at M3; training before M5; hypercare daily check-ins 16–27 March | Shift handover notes + training sessions | NOC Manager |
| C8 | Wider teleport staff | Awareness: what is changing, when, who to contact | Monthly all-hands note; cutover weekend notice | Internal newsletter / noticeboard | Project Manager |
| C9 | Finance / Procurement | Cost actuals vs budget, forecast to complete, contingency status | Monthly | Cost report | Project Manager / Finance Officer |

## Cutover weekend communications (14–15 March 2026)

- **Cutover bridge:** a single voice bridge open Sat 23:00 – Sun 06:00 JST, chaired by the Project Manager. All cutover roles (see RACI) join; no side channels for decisions.
- **Status cadence:** PM posts a bridge status update every 60 minutes (services migrated / validated / remaining), mirrored to the Sponsor and Customer Success by message.
- **Decision points:** Go/No-Go outcome (13 March) communicated to all stakeholders the same day; rollback decision, if taken, communicated to the Sponsor and customers immediately, with the recovery plan.
- **Completion notice:** "all services live and validated" message to customers within 1 hour of Wave 2 validation sign-off (WBS 4.3).

## Escalation path

1. Issue → Project Manager (same business day).
2. Unresolved or milestone-threatening → Sponsor (within 24 hours, or immediately during the cutover window).
3. Customer-impacting → VP Service Delivery + Customer Success Manager jointly.

## Rules

- One source of truth: status reports, the risk register and the change log live in the project folder; chat messages are not records.
- Customer communications are sent only by Customer Success — engineering never contacts customers directly about windows or impacts.
- Any change to this plan (audiences, cadence, channels) is itself recorded in the change log if it affects a baseline commitment.
