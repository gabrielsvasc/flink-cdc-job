# Requirements — Metadata-Driven CDC Pipeline

Inputs: the initial description [desc], `ideation/intent-capture/intent-statement.md` (intent-statement), `ideation/scope-definition/scope-document.md` (scope-document) with `intent-backlog.md`, `ideation/feasibility/constraint-register.md`, `inception/practices-discovery/team-practices.md` (team-practices), and the answers in `requirements-analysis-questions.md`.

Priorities follow the scope document: **Must** = minimum viable scope, **Should** = first version if time allows, **Could** = only if time remains.

## Intent Analysis

- **Goal:** demonstrate, end to end and locally, that replicating a new PostgreSQL table into an Iceberg lakehouse takes only a metadata entry — no new job, no redeploy, no code change [desc], intent-statement.md.
- **Audience:** a data / platform engineering team that today runs one pipeline job per replicated table (intent-statement.md).
- **Kind of work:** greenfield, multi-component, standard complexity; a learning / portfolio reference project (intent-statement.md).
- **Success measures** (intent-statement.md, made measurable here): onboarding by metadata only (FR1.2), onboarding without interruption within 2 minutes (NFR2), freshness within 1 minute (NFR1).

## Functional Requirements

### FR1 — Metadata-driven table registration

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| FR1.1 | A metadata entry names one PostgreSQL source table, its target lakehouse table, and optional per-table options, including how the lakehouse table is partitioned. The row key is taken from the source table's primary key and all columns are copied. | Must | [Q3] |
| FR1.2 | Registering a table needs only a metadata entry: no new job, no redeploy and no code change. | Must | intent-statement.md, scope-document.md |
| FR1.3 | A malformed metadata entry, one naming a source table that does not exist, or one whose target is already used by another entry is refused with a message naming the entry and the reason; every other registered table keeps replicating. | Must | [assumption] corner sweep |
| FR1.4 | Registering a source table without a primary key is refused with a message naming the table. | Must | [Q5] |
| FR1.5 | Removing a table's metadata entry stops its replication; the lakehouse table and its data stay. | Must | [Q6] |

### FR2 — Change capture and application

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| FR2.1 | When a table is registered and its source already holds rows, those rows are copied to the lakehouse table first, then changes follow, with no change lost or applied twice at the hand-over. | Must | [Q4] |
| FR2.2 | A row inserted in a registered source table appears in its lakehouse table. | Must | scope-document.md |
| FR2.3 | A row updated in a source table shows the updated values in its lakehouse table; when one row changes several times, the lakehouse keeps the last value. | Must | scope-document.md, feasibility-questions.md Q8 |
| FR2.4 | A row deleted from a source table is removed from its lakehouse table. | Must | scope-document.md, feasibility-questions.md Q8 |
| FR2.5 | Columns of these PostgreSQL types are carried with their values unchanged: integer types, numeric, text / varchar, boolean, date, timestamp without time zone, timestamp with time zone. A table holding any other column type is refused at registration with a message naming the column and its type. | Must | [Q8] |
| FR2.6 | One pipeline replicates 4–10 registered tables at the same time. | Must | scope-document.md |

### FR3 — Onboarding while the pipeline runs

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| FR3.1 | A table registered while the pipeline runs starts replicating without stopping replication of the other tables. | Should | scope-document.md, intent-statement.md |
| FR3.2 | Only if the onboarding experiment shows FR3.1 is not possible: registering a table triggers an automatic restart from saved state, with no change lost or applied twice. | Should (conditional) | scope-document.md, intent-backlog.md IB-10 |

### FR4 — Source column changes

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| FR4.1 | A column added to a registered source table appears in its lakehouse table with no manual step; earlier rows show it as empty. | Could | feasibility-questions.md Q9, scope-document.md |
| FR4.2 | When a source column is dropped, renamed or changes type, the pipeline does not silently write wrong data: it reports the table and column as needing manual handling, and the README documents the manual procedure. | Should | feasibility-questions.md Q9, [assumption] corner sweep |

### FR5 — Synthetic change generator

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| FR5.1 | A generator produces inserts, updates and deletes on 4–10 source tables at a chosen total rate, up to 1,000 changes per second. | Must | scope-document.md, intent-backlog.md IB-03 |
| FR5.2 | Generated values are synthetic and cover every column type in FR2.5. | Must | constraint-register.md C-R1, [Q8] |

### FR6 — Querying the lakehouse

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| FR6.1 | Any replicated lakehouse table can be queried during the demo, including the time a row was last changed in its source and the time it became visible in the lakehouse, so freshness can be measured (FR8). | Must | scope-document.md, [Q2] |

### FR7 — Source-vs-lakehouse comparison check

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| FR7.1 | The check compares, per registered table, the row count of the source table and its lakehouse table. | Must | [Q7] |
| FR7.2 | The check compares the set of primary keys on both sides and lists keys present on one side only. | Must | [Q7] |
| FR7.3 | The check compares a per-row checksum of column values for every key present on both sides and lists keys whose values differ. | Must | [Q9] |
| FR7.4 | The check reports, per table, "match" or the differences found, and ends with an overall pass / fail. | Must | scope-document.md |
| FR7.5 | The check runs while no changes are in flight: the generator is stopped and the pipeline has caught up. | Must | [assumption] |

### FR8 — Freshness measurement

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| FR8.1 | A written procedure measures, for a sample of at least 20 changes made while the generator runs at the target rate, the delay between the change in the source and its visibility in the lakehouse. | Must | scope-document.md, [Q2] |
| FR8.2 | The measured result is recorded and judged against NFR1. | Must | [Q2] |

### FR9 — Local environment and operation

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| FR9.1 | One documented command starts the whole local stack (PostgreSQL, Kafka, Flink, lakehouse) and submits the pipeline; a smoke check confirms that a row written to PostgreSQL appears in its lakehouse table. | Must | team-practices.md (Deployment), constraint-register.md C-T4 |
| FR9.2 | A documented manual command compacts a lakehouse table's small files. | Should | scope-document.md, [assumption] feasibility R4 |
| FR9.3 | A README explains the architecture and how to run the demo, the comparison check and the freshness measurement. | Should | scope-document.md |

## Non-Functional Requirements

| ID | Category | Requirement | Pass / fail criterion | Source |
|----|----------|-------------|-----------------------|--------|
| NFR1 | Performance (freshness) | Source changes are visible in the lakehouse quickly under load. | With the generator at 1,000 changes per second in total across 4–10 tables, at least 95% of measured changes (sample ≥ 20) are visible within 60 seconds and none takes longer than 2 minutes. | intent-statement.md, feasibility-questions.md Q7, [Q2] |
| NFR2 | Performance (onboarding) | A newly registered table starts replicating quickly. | The first change to a table registered while the pipeline runs is visible in its lakehouse table within 2 minutes of the metadata entry being saved (with FR3.2, the restart is included in the 2 minutes). | intent-statement.md, [Q1] |
| NFR3 | Throughput | The pipeline keeps up with the target load. | At 1,000 changes per second for 10 minutes, the delay measured at the end is no larger than at the start (no growing backlog). | feasibility-questions.md Q7, [assumption] |
| NFR4 | Reliability | Stopping and restarting the pipeline loses or duplicates nothing. | After the pipeline is stopped mid-load and restarted, and the generator then stopped, the comparison check (FR7) passes for every table. | scope-document.md (fidelity), [assumption] corner sweep |
| NFR5 | Resource | The demo runs on the developer's machine. | The full stack plus the generator at target rate runs on one machine with 16 GB RAM and Docker, with no container restarted for lack of memory during a 10-minute run. | constraint-register.md C-T4 |
| NFR6 | Security | No secrets or real data. | No credential appears in the repository (connection settings come from environment or local config outside version control); only synthetic data is loaded. | project.md Forbidden rules, constraint-register.md C-R1 |
| NFR7 | Maintainability | Code quality is enforced by the build. | The Maven build in GitHub Actions passes before merge, with ≥ 80% line coverage (excluding generated and start-up / wiring code), an automatic formatter and a blocking static checker. | team-practices.md |
| NFR8 | Reproducibility | Component versions are fixed. | The versions of PostgreSQL, Kafka, Flink, Iceberg and every connector are pinned in the repository. | project.md Mandated rule |
| NFR9 | Observability (minimal) | Failures are visible without a dashboard. | Every refused registration (FR1.3, FR1.4, FR2.5), every column change needing manual handling (FR4.2) and every pipeline error is written to the logs with the table it concerns. | scope-document.md (monitoring out), [assumption] |

## Constraints

- PostgreSQL is the only source; the stack is PostgreSQL, Kafka, Flink and Iceberg; code in Java with Maven (constraint-register.md C-T1–C-T3, team-practices.md).
- Local or demo environment only, on one 16 GB machine with Docker; free and open-source tools only (constraint-register.md C-T4, C-O3).
- One developer, a few weeks of part-time work (constraint-register.md C-O1, C-O2).
- Synthetic data only; no secrets in the repository; component versions pinned (project.md).
- Tests: end-to-end check first, then code, then unit tests per layer; 80% coverage floor; CI in GitHub Actions before merge (team-practices.md).
- The onboarding experiment runs before the walking skeleton and decides FR3.1 vs FR3.2 (scope-document.md, team-practices.md).

## Assumptions

- [assumption] The 1,000 changes per second target is a total across all registered tables (feasibility-assessment.md A1).
- [assumption] Metadata entries are edited directly (no user interface); where they are stored is a design decision for later stages (intent-statement.md).
- [assumption] Freshness and the comparison check are run by hand by the developer; neither runs continuously.
- [assumption] FR1.3, FR2.5's refusal rule, FR4.2, FR7.5, NFR3, NFR4 and NFR9 are defaults from the corner sweep, not stated by you; correct any that do not fit.
- [assumption] Each source table has at most a few hundred thousand rows, so the initial copy (FR2.1) and the comparison check finish in minutes on the local machine.

## Out of Scope

- Monitoring or dashboards; scheduled automatic compaction (scope-document.md).
- Automatic handling of dropped, renamed or retyped columns (manual, FR4.2).
- Column types outside FR2.5 (uuid, json / jsonb, arrays and others) [Q8].
- Choosing columns per table, column renames in metadata [Q3].
- Deleting the lakehouse table when an entry is removed [Q6].
- Tables without a primary key [Q5].
- A metadata user interface, cloud or production deployment, other source databases, real or personal data (intent-statement.md, constraint-register.md).

## Open Questions

- Where metadata lives and how the pipeline notices a change to it — decided in design stages.
- The outcome of the onboarding experiment, which selects FR3.1 or FR3.2.
- Which per-table options beyond partitioning (FR1.1) are offered — settled in functional design.

## Sources

- Initial description: build a full CDC project using Flink, Kafka, Iceberg and PostgreSQL; the Flink job must be metadata-driven, so every new table is a metadata entry, not a job [desc]
- Workflow-selected scope: `mvp` [scope]
- `ideation/intent-capture/intent-statement.md`
- `ideation/feasibility/feasibility-assessment.md`, `constraint-register.md`, `feasibility-questions.md`
- `ideation/scope-definition/scope-document.md`, `intent-backlog.md`
- `inception/practices-discovery/team-practices.md`; `aidlc/spaces/default/memory/project.md` (Mandated / Forbidden rules)
- `inception/requirements-analysis/requirements-analysis-questions.md` (Q1–Q9)

## Assumptions & Open Questions

- [assumption] Defaults from the corner sweep (FR1.3, FR2.5 refusal, FR4.2, FR7.5, NFR3, NFR4, NFR9) await your correction at the gate.
- [assumption] Source tables stay small enough for minutes-long initial copies and checks.
- Open: metadata storage and change detection; onboarding experiment outcome; per-table options beyond partitioning.
