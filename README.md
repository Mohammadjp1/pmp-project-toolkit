# PMP Project Toolkit

A practical project-management document toolkit, built the way the documents are actually used on a live engineering project — not blank templates. Every document in this kit is **filled in for one complete worked example**, so you can see how the pieces connect: the charter sets the milestones, the WBS decomposes the scope, the risk register prices the uncertainty, and the change log shows what happened when reality pushed back.

## The worked example

**Project SkyBridge — Teleport Platform Migration**

Migrating all live customer services at a Tokyo satellite teleport from a legacy baseband platform to a new IP-based platform — with **zero customer-visible downtime**. The project runs from initiation on 5 January 2026 to closure on 10 April 2026, with an approved budget of ¥48,000,000 and a weekend cutover window on 14–15 March 2026.

## How the documents are used across the project lifecycle

| Phase (PMBOK® process groups) | Documents | What they do on a real project |
|---|---|---|
| **Initiating** | `project-charter.md`, `stakeholder-register.md` | The charter authorises the project, names the sponsor and project manager, and fixes the high-level scope, budget and milestones. The stakeholder register is started here and maintained throughout. |
| **Planning** | `scope-statement.md`, `wbs.md` / `wbs.csv`, `schedule-milestones.md`, `raci-chart.md`, `communications-plan.md`, `risk-register.md` | Planning turns the charter into an executable baseline: what will be delivered (scope), broken into owned work packages (WBS), sequenced against milestones and a critical path, with clear decision rights (RACI), a communication rhythm, and a quantified, owned risk register. |
| **Executing** | `communications-plan.md`, `raci-chart.md` (day-to-day) | The team builds the new platform in parallel with the live one, runs acceptance and rollback testing, and keeps customers informed ahead of every migration wave. |
| **Monitoring & Controlling** | `risk-register.md`, `change-log.md`, `schedule-milestones.md` | Progress is tracked against the milestone baseline. Risks are reviewed weekly and re-scored. Every deviation from the baseline goes through the change log — nothing changes silently. |
| **Closing** | `lessons-learned.md`, `change-log.md` (final dispositions) | After hypercare and handover to the NOC, the project closes with a lessons-learned review so the next migration starts smarter. |

## File map

```
pmp-project-toolkit/
├── README.md                        ← you are here
└── docs/
    ├── project-charter.md           Authorises Project SkyBridge; business case, objectives, budget, milestones
    ├── scope-statement.md           Deliverables, acceptance criteria, exclusions
    ├── wbs.md                       Work breakdown structure (3 levels) with ownership and durations
    ├── wbs.csv                      The same WBS in machine-readable form (ID, name, owner, duration)
    ├── schedule-milestones.md       Milestone baseline, dependencies, critical path
    ├── raci-chart.md                Who is Responsible / Accountable / Consulted / Informed for each key activity
    ├── stakeholder-register.md      Stakeholders, power/interest, engagement strategy
    ├── communications-plan.md       Who gets what information, when, through which channel
    ├── risk-register.md             12 quantified risks with response strategies and contingencies
    ├── risk-register.csv            The same risk register in machine-readable form
    ├── change-log.md                Change requests and their dispositions (3 worked examples)
    └── lessons-learned.md           Closing review: what worked, what didn't, what to repeat
```

## How to use this toolkit on your own project

1. Start from the charter — if you can't fill in the business case and success criteria, the project isn't ready to start.
2. Copy the WBS pattern: decompose until every work package has one owner and a duration you can defend.
3. Score risks with Probability × Impact and give every high-scoring risk a named owner and a funded contingency.
4. Run changes through the log. On SkyBridge, three change requests were raised; the log shows why two were approved and one was deferred — that discipline is what protected the cutover date.

## About the author

Built by **Mohammad Monirul Islam** — Senior Satellite Network Engineer at SES Satellites, Tokyo; previously Principal Technician, NOC at Intelsat, where he received the Intelsat Best Employee Award (January 2024). Technical project management is one of his core professional skills, applied here to the kind of infrastructure migration he works on in satellite ground systems and teleport operations.

*PMBOK® and PMP® are registered marks of the Project Management Institute, Inc. This toolkit is an independent worked example, not an official PMI publication.*
