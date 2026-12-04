# Lessons Learned — Project SkyBridge: Teleport Platform Migration

> **PMP concept — Lessons learned (Closing).** At closure, the project team records what actually happened versus what was planned, while the memory is fresh. Good lessons are specific, evidenced and reusable — "communicate more" is not a lesson; "issue window requests six weeks out, because the broadcast customer's freeze calendar is set a quarter ahead" is. This register feeds the next project's planning instead of letting every team re-learn the same things at full price.

---

| Field | Detail |
|---|---|
| Project | Project SkyBridge — Teleport Platform Migration |
| Closure date | 10 April 2026 (Milestone M6) |
| Facilitator | Mohammad Monirul Islam, Project Manager |
| Participants | Sponsor, Technical Lead, RF Engineer, Network Engineer, NOC Manager, Vendor Lead, Customer Success Manager, Procurement Officer |

## Outcome summary

All six milestones met (M4 as re-baselined by CR-002). 100% of in-scope services migrated with zero customer-visible downtime. Final cost ¥46,930,000 against the ¥48,000,000 budget. Handover to the NOC accepted at M5, 27 March 2026.

## What went well — repeat these

1. **The rollback rehearsal earned its place on the critical path.** Rehearsing rollback in testing (WBS 3.3.2) surfaced two runbook errors — a wrong restoration order for the IP configuration and an out-of-date contact list — in February, when fixing them cost hours. In the cutover window they would have cost the migration. *Lesson: for any zero-downtime migration, rehearse the way back, not just the way forward, and record the timings.*
2. **Make-before-break removed the drama from cutover night.** Because the legacy path stayed live until each service validated on the new platform, no step in the window was irreversible. The 04:00 rollback deadline (R-04) was never close to being needed. *Lesson: architecture that keeps retreat possible is worth more than schedule pressure.*
3. **The Wave 1 pilot (28 February – 1 March) de-risked Wave 2.** Migrating internal/test services first proved the method, the runbook and the validation checks on services where a mistake was cheap. Wave 2 then ran as a repetition, not an experiment.
4. **Early stakeholder work paid off.** The broadcast customer's blackout was known in January because window discussions started at charter stage. CR-002 moved the cutover calmly in February; discovered in March, the same fact would have been a crisis.
5. **Pre-delegated rollback authority kept the bridge calm.** Everyone on the cutover bridge knew the PM could order rollback without escalation, and knew the criteria. Decisions stayed technical, not hierarchical.

## What did not go well — fix these next time

6. **The legacy configuration audit started too late.** WBS 3.1 found 4 of 23 services running with undocumented settings (R-05 materialised, as its probability of 4 predicted). The audit finished in time, but only by pulling the Technical Lead off design review for two days. *Lesson: audit the as-is configuration during Initiating, before design starts — the design is only as good as the inventory beneath it.*
7. **Vendor knowledge was thinner than the contract suggested.** The vendor's named support engineer was excellent; the backup had never seen our configuration (R-02 partially materialised). The design-review recordings and internal knowledge transfer covered the gap, but by luck of scheduling, not by design. *Lesson: "named backup" must mean "briefed and has logged into the system" — verify it, don't file it.*
8. **One customer's approval process was slower than its contract implied.** A single enterprise customer took five weeks to approve its window (R-06), finishing days before the cutover. *Lesson: window requests go out six weeks ahead minimum, with a named escalation date agreed at the time of the request — not when it becomes urgent.*
9. **Expedited shipping was an unforced cost.** A ¥650,000 expedite fee (R-12) was paid because a purchase order waited four working days for an internal signature. *Lesson: for critical-path procurement, agree a delegated fast-track approval in the charter phase; the fee bought back less time than the signature queue consumed.*
10. **Training competed with hypercare.** NOC training (WBS 5.2) ran during hypercare, when the NOC was also at its busiest. It completed, but two sessions had to be repeated for the night shift. *Lesson: schedule operator training before cutover, using the parallel-run platform — it is a better classroom than the live one anyway.*

## Recommendations carried forward

- Adopt this toolkit's documents as the starting template for the Phase 2 SCPC migration, with lessons 6, 7, 9 and 10 written into its plan as explicit actions.
- Add "configuration audit" as a standard Initiating-phase activity for all teleport infrastructure projects.
- Keep the dual-monitoring pattern (old + new NMS views) as standard practice for any future platform transition (R-11 response worked exactly as designed).

## Closure sign-off

| Role | Decision |
|---|---|
| Project Manager — Mohammad Monirul Islam | Lessons register issued, 10 April 2026 |
| Sponsor — Director, Ground Systems Operations | Closure approved (M6), 10 April 2026 |
