# Intent Backlog — Metadata-Driven CDC Pipeline

Prioritized proto-Units for the first version, derived from `ideation/intent-capture/intent-statement.md` (intent-statement), `ideation/feasibility/feasibility-assessment.md` (feasibility-assessment), `ideation/feasibility/constraint-register.md` (constraint-register) and `scope-definition-questions.md`. These are capability slices, not a design: Units Generation turns them into the actual work breakdown.

Prioritization: MoSCoW, then ordered by dependency and risk-first sequencing [Q2]. Size is relative (S ≈ 1–2 days, M ≈ 3–5 days, L ≈ 1–2 weeks of part-time work) and is an estimate, not a commitment.

## Backlog

| ID | Item | Priority | Size | Depends on | Done when | Source |
|----|------|----------|------|-----------|-----------|--------|
| IB-01 | Onboarding experiment: can a running pipeline start capturing and writing a table it was not started with? | Must | S | — | A written yes / no, with what was tried; decides IB-09 vs IB-10 | [Q2] [Q3], feasibility-assessment.md (R1) |
| IB-02 | Local environment: PostgreSQL, Kafka, Flink and the lakehouse run on one machine with free tools | Must | M | — | Starts with one documented command on a 16 GB machine | constraint-register.md (C-T4, C-O3) |
| IB-03 | Synthetic change generator: inserts, updates and deletes at a chosen rate, up to ~1,000 changes per second | Must | S | IB-02 | Produces the chosen mix and rate on 4–10 tables | [Q5], feasibility-questions.md Q7 |
| IB-04 | One table end to end with inserts, updates and deletes | Must | M | IB-02, IB-03 | Its lakehouse table reflects every insert, update and delete of the source | [Q1] |
| IB-05 | Query the lakehouse tables | Must | S | IB-04 | Any replicated table can be queried during the demo | [Q5] [Q8] |
| IB-06 | 4–10 tables served by one pipeline from metadata | Must | L | IB-04 | Each extra table is added by a metadata entry only: no new job, no redeploy, no code change | [Q1] [Q4], intent-statement.md |
| IB-07 | Source-vs-lakehouse comparison check | Must | S | IB-05, IB-06 | Reports, per table, whether lakehouse and source match, and the differences if not | [Q8] |
| IB-08 | Manual freshness measurement with a written procedure | Must | S | IB-05, IB-06 | A recorded measurement shows changes visible within 1 minute at up to ~1,000 changes per second | [Q8], intent-statement.md |
| IB-09 | Onboard a new table while the pipeline runs, no restart | Should | M | IB-01, IB-06 | A table registered at runtime starts replicating within the agreed bound, pipeline uninterrupted | [Q1], intent-statement.md |
| IB-10 | Fallback: short automatic restart on onboarding, no data lost | Should (only if IB-01 says no) | M | IB-01, IB-06 | Registering a table triggers an automatic restart from saved state; no change is lost or duplicated | [Q3] |
| IB-11 | README: architecture and how to run the demo | Should | S | IB-06 | A new reader can run the demo from the README alone | [Q5] |
| IB-12 | Documented manual compaction command | Should | S | IB-06 | The command compacts a table's small files and is documented | [Q6], feasibility-assessment.md (R4) |
| IB-13 | Added source columns picked up automatically | Could | M | IB-06 | A column added to a source table appears in its lakehouse table with no manual step | [Q1], feasibility-questions.md Q9 |

## Won't have (this time)

| Item | Source |
|------|--------|
| Monitoring or dashboards | [Q7] |
| Scheduled automatic compaction | [Q6] |
| Automatic handling of dropped, renamed or retyped columns | feasibility-questions.md Q9 |
| Metadata user interface, cloud deployment, other source databases, real data | intent-statement.md, constraint-register.md |

## Capacity check

- Must items: IB-01 to IB-08, about 3–4 part-time weeks by the sizes above. That is most of "a few weeks of part-time work" [assumption], so Should items are likely to slip unless the Must items go faster than estimated.
- The minimum viable scope ends at IB-08; the sequence in `scope-document.md` stops cleanly there.

## Sources

- Initial description [desc]
- Workflow-selected scope: `mvp` [scope]
- `ideation/intent-capture/intent-statement.md`
- `ideation/feasibility/feasibility-assessment.md`, `constraint-register.md`, `feasibility-questions.md`
- `ideation/scope-definition/scope-definition-questions.md` (Q1–Q8)

## Assumptions & Open Questions

- [assumption] Sizes are rough estimates for one person working part-time; they are re-estimated in delivery planning.
- [assumption] Only one of IB-09 and IB-10 is built, chosen by the outcome of IB-01 [Q3].
- Open question: the agreed upper bound for "within minutes" onboarding (IB-09's "done when") is set during requirements analysis (intent-statement.md).
