# Scope Document — Metadata-Driven CDC Pipeline

Inputs: `ideation/intent-capture/intent-statement.md` (intent-statement), `ideation/feasibility/feasibility-assessment.md` (feasibility-assessment), `ideation/feasibility/constraint-register.md` (constraint-register), and the answers in `scope-definition-questions.md`.

## Goal of the first version

A runnable local demo showing that **replicating a new PostgreSQL table into the lakehouse takes only a metadata entry**, with inserts, updates and deletes reproduced, for 4–10 tables served by one pipeline (intent-statement.md, [Q1] [Q4]).

## Minimum viable scope

The first version is a success at minimum when all of these hold [Q1] [Q8]:

1. One table is replicated end to end: inserts, updates and deletes in PostgreSQL appear in its lakehouse table.
2. 4–10 tables are replicated by one pipeline, each added through a metadata entry only: no new job, no redeploy, no code change.
3. A comparison check shows each lakehouse table matches its source table.
4. Freshness (a change visible within 1 minute at up to ~1,000 changes per second) is measured by hand and recorded.

## In scope

| Capability | Priority | Source |
|-----------|----------|--------|
| Short experiment: can a running pipeline pick up a new table without a restart? Done first | Must | [Q2], feasibility-assessment.md (R1) |
| Local environment: every component runs on one machine with free tools | Must | constraint-register.md (C-T4, C-O3) |
| Synthetic change generator: inserts, updates and deletes at a chosen rate | Must | [Q5] |
| One table end to end with inserts, updates and deletes | Must | [Q1] |
| 4–10 tables served by one pipeline from metadata | Must | [Q1] [Q4] |
| A way to query the lakehouse tables (needed to measure freshness by hand) | Must | [Q5] [Q8] |
| Source-vs-lakehouse comparison check | Must | [Q8] |
| Manual freshness measurement, with a written procedure | Must | [Q8] |
| A new table onboarded while the pipeline runs, no restart | Should | [Q1], intent-statement.md |
| Short automatic restart on onboarding, **only if** the experiment shows "no restart" is impossible | Should (conditional) | [Q3] |
| README explaining the architecture and how to run the demo | Should | [Q5] |
| Documented manual compaction command for the lakehouse tables | Should | [Q6] |
| Added source columns picked up automatically | Could | [Q1], feasibility-questions.md Q9 |

## Out of scope (first version)

| Item | Reason | Source |
|------|--------|--------|
| Monitoring or dashboards (lag, throughput, errors) | Excluded; freshness is measured by hand instead | [Q7] |
| Automated compaction on a schedule | Manual command only | [Q6] |
| Automatic handling of dropped, renamed or retyped columns | Manual handling | feasibility-questions.md Q9 |
| A user interface for metadata | Metadata is edited directly | intent-statement.md |
| Production or cloud deployment | Local or demo environment only | intent-statement.md |
| Source databases other than PostgreSQL | PostgreSQL only | intent-statement.md |
| Real or personal data | Synthetic data only | constraint-register.md (C-R1) |
| Paid tools or services | Zero budget | constraint-register.md (C-O3) |

## Sequencing

Risk first [Q2]:

1. **Experiment** — settle whether a running pipeline can pick up a new table without a restart (feasibility risk R1). Its outcome decides whether the restart fallback is needed [Q3].
2. **One table end to end** — local environment, generator, one table with inserts / updates / deletes, query capability.
3. **Many tables from metadata** — 4–10 tables, comparison check, freshness measured by hand. **This completes the minimum viable scope.**
4. **Onboarding while running** (or the restart fallback, if the experiment failed).
5. **README and compaction command.**
6. **Automatic added columns**, if time remains.

Each step ends in a working demo, so stopping after step 3 still delivers the first version (feasibility-assessment.md, R2 fallback).

## Value stream

How a table goes from "registered" to "proven", at capability level:

```mermaid
flowchart LR
  A["Engineer adds a metadata entry"] --> B["Pipeline starts capturing the table"]
  B --> C["Changes reach the lakehouse table"]
  C --> D["Table is queryable"]
  D --> E["Comparison check: matches source"]
  D --> F["Freshness measured by hand"]
```

<!-- Text fallback: an engineer adds a metadata entry; the pipeline starts capturing the table; its changes reach the lakehouse table; the table becomes queryable; then the comparison check confirms it matches its source and freshness is measured by hand. -->

## Scope vs timeline

The minimum viable scope (sequence steps 1–3) is sized to fit a few weeks of part-time work (constraint-register.md, C-O2); steps 4–6 are what slips if it does not [Q1]. Rough sizing is in `intent-backlog.md`.

## Sources

- Initial description: build a full CDC project with Flink, Kafka, Iceberg and PostgreSQL where the Flink job is metadata-driven [desc]
- Workflow-selected scope: `mvp` [scope]
- `ideation/intent-capture/intent-statement.md`
- `ideation/feasibility/feasibility-assessment.md`, `constraint-register.md`, `raid-log.md`, `feasibility-questions.md`
- `ideation/scope-definition/scope-definition-questions.md` (Q1–Q8)

## Assumptions & Open Questions

- [assumption] The intent's success metric "a newly registered table starts replicating within minutes while the pipeline keeps running" stays a target, but it is Should for the first version because you allowed it to slip [Q1]. If it slips, the first version meets two of the intent's three success metrics.
- [assumption] The experiment in sequence step 1 is time-boxed to a few days; the exact box is set in delivery planning.
- [assumption] The upper bound for "within minutes" onboarding is still open (intent-statement.md) and is set during requirements analysis.
