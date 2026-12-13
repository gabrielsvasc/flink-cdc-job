# Feasibility Assessment — Metadata-Driven CDC Pipeline

Input: `ideation/intent-capture/intent-statement.md` (intent-statement), plus the answers in `feasibility-questions.md`. No market research was run for this workflow, so competitive-analysis, market-trends and build-vs-buy were not available.

## Verdict

**Feasible, with conditions.** The project can be built and demonstrated by one person on a local machine with free tools. Two of its promises carry real uncertainty and should be proven first, in a short early experiment, before the rest of the work depends on them:

1. A table registered while the pipeline is running starts replicating with no restart (intent-statement success metric "Onboarding without interruption").
2. Inserts, updates **and deletes** are reproduced so each lakehouse table matches its source, within 1 minute, at up to about 1,000 changes per second [Q7] [Q8].

If either cannot be proven within the first week of work, the fallback is to relax that promise (see "Fallbacks" below) rather than extend the timeline.

## What the project must achieve

| Goal | Target | Source |
|------|--------|--------|
| Onboard a new table | Only a metadata entry; no new job, no redeploy, no code change | intent-statement.md |
| Onboard without interruption | Starts replicating "within minutes", pipeline keeps running | intent-statement.md |
| Freshness | A source change visible in the lakehouse within 1 minute | intent-statement.md |
| Load for the freshness target | Up to about 1,000 changes per second in total | [Q7] |
| Fidelity | Inserts, updates and deletes; each lakehouse table matches its source | [Q8] |
| Column changes | Added columns picked up automatically; drop, rename and type change handled manually | [Q9] |

## Technical viability

| Area | Assessment | Confidence |
|------|------------|-----------|
| Capturing changes from PostgreSQL | Well-trodden. PostgreSQL publishes row changes through logical replication, and the named stack has open-source connectors for it. | High |
| Load of ~1,000 changes per second | Small for this class of tools; a single local machine with 16 GB RAM should sustain it [Q3] [Q7]. | High (hypothesis until measured) |
| 1-minute freshness | Freshness is bounded by how often the lakehouse commits new data. Commit intervals well under a minute are normal, so the target is reachable; the cost is many small files that need periodic compaction. | Medium-High |
| Reproducing updates and deletes | The lakehouse table format supports row-level updates and deletes. Frequent row-level deletes add delete files that slow reads until compacted; at demo scale this is manageable but must be planned [Q8]. | Medium |
| One pipeline serving many tables from metadata | The core idea of the project. Routing changes of many tables through one running pipeline is a known pattern; the open point is how much of it the open-source connectors do and how much must be written in Java [Q1] [Q2]. | Medium |
| New table with no restart | **Main uncertainty.** Whether a running pipeline can begin capturing a table it was not started with, and begin writing to a lakehouse table that did not exist at start, depends on connector capabilities and versions that are not yet verified. Some connector versions are known to require a restart to pick up newly added tables. | Low-Medium (assumption) |
| Added columns picked up automatically | Depends on the same connector capabilities as the previous row; added columns are the easiest schema change to support [Q9]. | Medium (assumption) |
| Running everything locally | All pieces are available as free container images; 16 GB RAM with Docker is enough for one instance of each, though not generous [Q3] [Q5]. | High |

## Risk summary

The full list, with likelihood, impact and mitigation, is in `raid-log.md`. The five that matter most:

| ID | Risk | Rating |
|----|------|--------|
| R1 | New-table onboarding without restart is not supported by the connector versions, forcing a restart or a custom component | High |
| R2 | Scope does not fit "a few weeks of part-time work" [Q4] | High |
| R3 | Version mismatch between the four open-source components blocks progress | Medium |
| R4 | Frequent commits and deletes degrade lakehouse read performance without compaction | Medium |
| R5 | Automatic added-column handling is unsupported on the chosen path and needs custom work | Medium |

## Fallbacks (if a condition cannot be met)

These are options to keep the project on time, not decisions; each would be confirmed with you before it changes scope.

- **R1 fallback**: onboarding a new table triggers an automatic, short restart from saved state, so no data is lost and no code changes — the "metadata entry only" goal still holds, the "no restart" goal is relaxed.
- **R2 fallback**: deliver in this order and stop where time runs out: (1) one table end to end with updates and deletes, (2) many tables from metadata, (3) onboarding while running, (4) automatic added columns.
- **R5 fallback**: move automatic added-column handling to a later version; all column changes manual in the first.

## Regulatory and compliance

No regulatory obligations: the pipeline carries synthetic, generated demo data only [Q6]. This holds only while no real personal data enters the pipeline; that is recorded as a constraint in `constraint-register.md`.

## Cost

Zero. Free and open-source tools only, running on your own machine [Q5]. No cloud account is involved (intent-statement.md: no production cloud deployment in the first version).

## Sources

- Initial description: build a full CDC project with Flink, Kafka, Iceberg and PostgreSQL where the Flink job is metadata-driven [desc]
- Workflow-selected scope: `mvp` [scope]
- `ideation/intent-capture/intent-statement.md` — problem, audience, success metrics and product boundaries
- `ideation/feasibility/feasibility-questions.md` — answers Q1–Q9 of this stage

## Assumptions & Open Questions

- [assumption] Load of ~1,000 changes per second is the total across all replicated tables, not per table [Q7].
- [assumption] A local 16 GB machine sustains ~1,000 changes per second with 1-minute freshness; to be measured, not assumed, once a first table runs end to end.
- [assumption] Whether a running pipeline can pick up a new table with no restart is unverified (R1); an early experiment settles it.
- [assumption] "Within minutes" for onboarding a new table still has no upper bound (carried from intent-statement.md); it is to be set as a number during requirements analysis.
- Open question: where the table metadata itself lives (a table, a file, a topic) is a design decision for a later stage, not decided here.
