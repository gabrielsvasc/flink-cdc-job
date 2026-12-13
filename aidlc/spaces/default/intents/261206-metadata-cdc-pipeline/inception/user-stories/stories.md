# User Stories — Metadata-Driven CDC Pipeline

Sources: `inception/requirements-analysis/requirements.md`, `personas.md`, `user-stories-questions.md` (Q1–Q4 and the confirmed summary). Personas: **Dana** (data engineer), **Victor** (demo viewer), **Olga** (developer-operator).

Grouping follows a table's journey (Q2): **1 Register → 2 Copy existing rows → 3 Stream changes → 4 Verify → 5 Operate**. Stories are small, one behaviour each, and each has its own end-to-end check (Q4). Priority is inherited from the requirements (MoSCoW).

⚑ marks an acceptance criterion that settles a point left open by the requirements review, as confirmed in the questions file (Q3). Check these at the gate.

"Lakehouse table" means the Iceberg table a metadata entry targets. "Freshness rule" means: of a sample of at least 20 changes, 95% are visible within 60 seconds and none takes longer than 2 minutes (NFR1).

## Story map

| Register | Copy existing rows | Stream changes | Verify | Operate |
|---|---|---|---|---|
| US1.1 Register by metadata (Must) | US2.1 Initial copy (Must) | US3.1 Inserts (Must) | US4.1 Generate load (Must) | US5.1 One-command start (Must) |
| US1.2 Invalid entry refused (Must) | | US3.2 Updates (Must) | US4.2 Query with change times (Must) | US5.2 Restart loses nothing (Must) |
| US1.3 No primary key refused (Must) | | US3.3 Deletes (Must) | US4.3 Counts and keys check (Must) | US5.3 Errors in logs (Must) |
| US1.4 Unsupported type refused (Must) | | US3.4 Type fidelity (Must) | US4.4 Checksum check (Must) | US5.4 Fits 16 GB (Must) |
| US1.5 Remove entry (Must) | | US3.5 Many tables at once (Must) | US4.5 Freshness measurement (Must) | US5.5 Build quality gate (Must) |
| US1.6 Edit refused, re-register (Must) | | US3.6 Dropped source table (Must) | US4.6 Sustained load (Must) | US5.6 Compaction command (Should) |
| US1.7 Register while running (Should) | | US3.7 Non-additive column change reported (Should) | | US5.7 README (Should) |
| US1.8 Restart fallback (Should, conditional) | | US3.8 Added column automatic (Could) | | |

MVP line: every Must story above. Should and Could stories follow if time allows (scope-document.md).

---

## 1 — Register

### US1.1 — Register a table with a metadata entry

**As** Dana, **I want** to register a PostgreSQL table by writing one metadata entry, **so that** it replicates to the lakehouse without a new job, redeploy or code change.

- **Priority:** Must · **Requirements:** FR1.1, FR1.2 · **Depends on:** US5.1

| ID | Acceptance criterion |
|---|---|
| AC1.1.1 | **Given** the pipeline is running with no entry for table `orders`, **when** I add an entry naming `orders` and its target lakehouse table, **then** `orders` replicates to its lakehouse table, and no job, deployment or code was added or changed. |
| AC1.1.2 | **Given** an entry with a partitioning option, **when** the lakehouse table is created, **then** it is partitioned as the entry says. |
| AC1.1.3 | **Given** an entry with no options, **when** the lakehouse table is created, **then** it has every source column, its row key is the source primary key, and it is unpartitioned. |
| AC1.1.4 | **Given** an entry with an unknown option name, **when** it is read, **then** it is refused as invalid (US1.2). |

INVEST: independent of other Register stories; small (one entry, one table); testable end to end.

### US1.2 — Refuse an invalid entry

**As** Dana, **I want** a malformed or conflicting entry to be refused with a clear reason, **so that** I fix it at once and other tables are not disturbed.

- **Priority:** Must · **Requirements:** FR1.3, NFR9 · **Depends on:** US1.1

| ID | Acceptance criterion |
|---|---|
| AC1.2.1 | **Given** an entry missing its source or target, **when** it is read, **then** it is refused and the log names the entry and the missing field. |
| AC1.2.2 | **Given** an entry naming a source table that does not exist, **when** it is read, **then** it is refused and the log names the entry and the table. |
| AC1.2.3 | **Given** an entry whose target is already used by another entry, **when** it is read, **then** it is refused and the log names both entries. |
| AC1.2.4 | **Given** a refused entry, **when** changes keep arriving for the other registered tables, **then** they keep replicating (comparison check passes for them). |

### US1.3 — Refuse a table without a primary key

**As** Dana, **I want** registration of a table without a primary key to be refused, **so that** I never get a lakehouse table that cannot reproduce updates and deletes.

- **Priority:** Must · **Requirements:** FR1.4, NFR9 · **Depends on:** US1.1

| ID | Acceptance criterion |
|---|---|
| AC1.3.1 | **Given** a source table with no primary key, **when** I register it, **then** registration is refused and the log names the table and the reason. |
| AC1.3.2 | **Given** that refusal, **when** I look at the lakehouse, **then** no lakehouse table was created for it. |
| AC1.3.3 | **Given** that refusal, **when** other registered tables change, **then** they keep replicating. |

### US1.4 — Refuse a table with an unsupported column type

**As** Dana, **I want** a table holding a column type the pipeline does not support to be refused at registration, **so that** no column is silently dropped or mangled.

- **Priority:** Must · **Requirements:** FR2.5, NFR9 · **Depends on:** US1.1

| ID | Acceptance criterion |
|---|---|
| AC1.4.1 | **Given** a source table with a `jsonb` column, **when** I register it, **then** registration is refused and the log names the column and its type. |
| AC1.4.2 | **Given** a source table using only supported types (FR2.5), **when** I register it, **then** registration succeeds. |
| AC1.4.3 | **Given** that refusal, **when** other registered tables change, **then** they keep replicating. |

### US1.5 — Remove a table's entry

**As** Dana, **I want** removing an entry to stop replication of that table while keeping its lakehouse data, **so that** I can retire a table without losing history.

- **Priority:** Must · **Requirements:** FR1.5 · **Depends on:** US1.1

| ID | Acceptance criterion |
|---|---|
| AC1.5.1 | **Given** a replicating table, **when** I remove its entry, **then** later changes to its source no longer reach its lakehouse table. |
| AC1.5.2 | **Given** that removal, **when** I query its lakehouse table, **then** the table and every row written before removal are still there. |
| AC1.5.3 | **Given** that removal, **when** other registered tables change, **then** they keep replicating. |

### US1.6 — Refuse edits to a registered entry; re-register cleanly

**As** Dana, **I want** changes to a registered entry's target or partitioning to be refused, and a re-registration to start from a clean copy, **so that** a lakehouse table never mixes two configurations or holds stale rows.

- **Priority:** Must · **Requirements:** FR1.3, FR1.5, FR2.1 · **Depends on:** US1.5, US2.1

| ID | Acceptance criterion |
|---|---|
| AC1.6.1 | ⚑ **Given** a registered entry, **when** I change its target or its partitioning, **then** the change is refused, the log says to remove and re-register instead, and replication continues with the old settings. |
| AC1.6.2 | ⚑ **Given** an entry that was removed and whose lakehouse table still holds rows, **when** I register it again, **then** the lakehouse table is emptied and the source is copied again, so the comparison check passes with no stale or duplicate rows. |
| AC1.6.3 | **Given** a re-registration, **when** it finishes, **then** changes made during and after the copy are present (as in US2.1). |

### US1.7 — Register a table while the pipeline runs

**As** Dana, **I want** a table I register while the pipeline runs to start replicating within 2 minutes without interrupting other tables, **so that** onboarding is a non-event.

- **Priority:** Should · **Requirements:** FR3.1, NFR2 · **Depends on:** US1.1, US2.1; selected by the onboarding experiment (scope-document.md)

| ID | Acceptance criterion |
|---|---|
| AC1.7.1 | ⚑ **Given** the pipeline replicating other tables and a new source table of up to 100,000 rows, **when** I save its entry, **then** its initial copy is complete and its first later change is visible in the lakehouse within 2 minutes of saving the entry. |
| AC1.7.2 | **Given** that onboarding, **when** it happens under generator load, **then** the other tables keep meeting the freshness rule throughout. |
| AC1.7.3 | ⚑ **Given** onboarding while running is not delivered (the experiment selected US1.8), **when** the requirements are checked, **then** the 2-minute bound applies to US1.8 instead, and this story is marked not delivered. |

### US1.8 — Restart automatically to pick up a new table (fallback)

**As** Dana, **I want** registering a table to trigger an automatic restart from saved state, **so that** onboarding still needs only metadata if a live pick-up is not possible.

- **Priority:** Should (only if the onboarding experiment shows US1.7 is not possible) · **Requirements:** FR3.2, NFR2, NFR4 · **Depends on:** US1.1, US5.2

| ID | Acceptance criterion |
|---|---|
| AC1.8.1 | **Given** the pipeline running, **when** I save a new entry, **then** the pipeline restarts by itself from saved state, with no manual step. |
| AC1.8.2 | **Given** that restart under generator load, **when** the generator is stopped and the pipeline has caught up, **then** the comparison check passes for every table (nothing lost or applied twice). |
| AC1.8.3 | ⚑ **Given** a new table of up to 100,000 rows, **when** I save its entry, **then** its first later change is visible within 2 minutes of saving, restart and initial copy included. |

---

## 2 — Copy existing rows

### US2.1 — Copy a table's existing rows before streaming

**As** Dana, **I want** a registered table's existing rows to be copied first and its changes to follow without gaps or doubles, **so that** the lakehouse table matches the source from the start.

- **Priority:** Must · **Requirements:** FR2.1 · **Depends on:** US1.1

| ID | Acceptance criterion |
|---|---|
| AC2.1.1 | **Given** a source table with 10,000 rows, **when** I register it with no load running, **then** the comparison check passes once the copy finishes. |
| AC2.1.2 | **Given** the generator changing that table during the copy, **when** the generator is stopped and the pipeline has caught up, **then** the comparison check passes (no change lost or applied twice at the hand-over). |
| AC2.1.3 | **Given** an empty source table, **when** I register it, **then** an empty lakehouse table is created and later inserts appear. |

---

## 3 — Stream changes

### US3.1 — Reproduce inserts

**As** Dana, **I want** rows inserted in a source table to appear in its lakehouse table, **so that** new data is available for analysis.

- **Priority:** Must · **Requirements:** FR2.2 · **Depends on:** US2.1

| ID | Acceptance criterion |
|---|---|
| AC3.1.1 | **Given** a registered table, **when** I insert a row, **then** the row appears in the lakehouse table with the same values. |
| AC3.1.2 | **Given** 1,000 inserts in one transaction, **when** the pipeline catches up, **then** all 1,000 rows are present, none twice. |
| AC3.1.3 | **Given** an insert in a transaction that is rolled back, **when** the pipeline catches up, **then** the row does not appear. |

### US3.2 — Reproduce updates

**As** Dana, **I want** updated rows to show their new values in the lakehouse, keeping the last value when a row changes several times, **so that** the lakehouse reflects the current state of the source.

- **Priority:** Must · **Requirements:** FR2.3 · **Depends on:** US3.1

| ID | Acceptance criterion |
|---|---|
| AC3.2.1 | **Given** a replicated row, **when** I update one of its columns, **then** the lakehouse row shows the new value and still exists once. |
| AC3.2.2 | **Given** a row updated five times within one second, **when** the pipeline catches up, **then** the lakehouse row holds the fifth value. |
| AC3.2.3 | **Given** an update that sets a column to NULL, **when** it is applied, **then** the lakehouse column is NULL. |
| AC3.2.4 | **Given** an update that changes the primary key, **when** it is applied, **then** the old key is gone and the new key is present with the row's values. |

### US3.3 — Reproduce deletes

**As** Dana, **I want** rows deleted from a source table to be removed from its lakehouse table, **so that** the lakehouse holds no rows the source no longer has.

- **Priority:** Must · **Requirements:** FR2.4 · **Depends on:** US3.1

| ID | Acceptance criterion |
|---|---|
| AC3.3.1 | **Given** a replicated row, **when** I delete it, **then** its key is no longer in the lakehouse table. |
| AC3.3.2 | **Given** a row inserted, updated and deleted within one second, **when** the pipeline catches up, **then** the key is absent from the lakehouse table. |
| AC3.3.3 | **Given** a row deleted and then inserted again with the same key, **when** the pipeline catches up, **then** the key is present once with the new values. |
| AC3.3.4 | ⚑ **Given** deletes during a run, **when** the comparison check runs, **then** it proves they were applied (the keys are absent on both sides); deletes are not timed for freshness. |

### US3.4 — Carry every supported type without loss

**As** Dana, **I want** values of every supported column type to arrive unchanged, **so that** queries on the lakehouse give the same answers as on the source.

- **Priority:** Must · **Requirements:** FR2.5 · **Depends on:** US3.1

| ID | Acceptance criterion |
|---|---|
| AC3.4.1 | **Given** a table with one column of each supported type (integer types, numeric, text / varchar, boolean, date, timestamp, timestamp with time zone), **when** rows are inserted, **then** each lakehouse value equals its source value. |
| AC3.4.2 | ⚑ **Given** NULL values and empty strings in text columns, **when** they are replicated, **then** NULL stays NULL and an empty string stays an empty string. |
| AC3.4.3 | ⚑ **Given** timestamps with microseconds, **when** they are replicated, **then** the microseconds are kept; timestamps with time zone denote the same instant. |
| AC3.4.4 | ⚑ **Given** a `numeric(12,4)` column, **when** values are replicated, **then** the lakehouse keeps precision 12 and scale 4 and every value is exact. |

### US3.5 — Replicate several tables at once

**As** Dana, **I want** one pipeline to replicate 4–10 tables at the same time, **so that** adding tables never means adding jobs.

- **Priority:** Must · **Requirements:** FR2.6, FR1.2 · **Depends on:** US3.1, US3.2, US3.3

| ID | Acceptance criterion |
|---|---|
| AC3.5.1 | **Given** 10 registered tables, **when** the generator changes all of them, **then** one pipeline job replicates all 10 (one job, not ten). |
| AC3.5.2 | **Given** that run, **when** the generator is stopped and the pipeline has caught up, **then** the comparison check passes for all 10 tables. |
| AC3.5.3 | **Given** one table receiving most of the load, **when** the run continues, **then** the other tables still meet the freshness rule. |

### US3.6 — Survive a dropped source table

**As** Dana, **I want** a registered source table that is dropped to stop only its own replication, **so that** one table's accident does not stop the others.

- **Priority:** Must · **Requirements:** FR1.3, FR1.5, NFR9 · **Depends on:** US3.5

| ID | Acceptance criterion |
|---|---|
| AC3.6.1 | ⚑ **Given** a registered table, **when** its source table is dropped, **then** its replication stops and the log names the table and the reason. |
| AC3.6.2 | ⚑ **Given** that drop, **when** other registered tables change, **then** they keep replicating and meet the freshness rule. |
| AC3.6.3 | ⚑ **Given** that drop, **when** I query its lakehouse table, **then** the table and its rows are still there. |

### US3.7 — Report a non-additive column change

**As** Dana, **I want** a dropped, renamed or retyped source column to be reported instead of written wrongly, **so that** I can apply the documented manual procedure.

- **Priority:** Should · **Requirements:** FR4.2, NFR9 · **Depends on:** US3.5

| ID | Acceptance criterion |
|---|---|
| AC3.7.1 | **Given** a registered table, **when** a column is dropped, renamed or changes type in the source, **then** the log names the table and column as needing manual handling. |
| AC3.7.2 | **Given** that report, **when** I inspect the lakehouse table, **then** no row was written with values in the wrong column or of the wrong type. |
| AC3.7.3 | **Given** that report, **when** other tables change, **then** they keep replicating. |
| AC3.7.4 | **Given** the README, **when** I follow its manual procedure for the change, **then** the table replicates again and the comparison check passes. |

### US3.8 — Pick up an added column automatically

**As** Dana, **I want** a column added to a source table to appear in its lakehouse table with no manual step, **so that** common schema growth needs no work.

- **Priority:** Could · **Requirements:** FR4.1 · **Depends on:** US3.4

| ID | Acceptance criterion |
|---|---|
| AC3.8.1 | **Given** a registered table, **when** I add a nullable column of a supported type to its source, **then** the column appears in the lakehouse table with no manual step. |
| AC3.8.2 | **Given** that column, **when** I query rows written before it was added, **then** they show it as NULL. |
| AC3.8.3 | **Given** an added column of an unsupported type, **when** it appears, **then** it is reported as needing manual handling (as in US3.7). |

---

## 4 — Verify

### US4.1 — Drive synthetic load with the generator

**As** Olga, **I want** a generator that makes inserts, updates and deletes on 4–10 tables at a chosen rate, **so that** the demo runs under realistic load with synthetic data only.

- **Priority:** Must · **Requirements:** FR5.1, FR5.2, NFR6 · **Depends on:** US5.1

| ID | Acceptance criterion |
|---|---|
| AC4.1.1 | **Given** a chosen total rate of 1,000 changes per second, **when** the generator runs for 1 minute, **then** it makes 60,000 ± 5% changes, a mix of inserts, updates and deletes, across the chosen tables. |
| AC4.1.2 | **Given** the generator's output, **when** I inspect the values, **then** every supported column type is covered and every value is synthetic. |
| AC4.1.3 | **Given** the generator is started and stopped, **when** I check the source, **then** it stops cleanly with no half-written transaction. |

### US4.2 — Query a lakehouse table, with change times

**As** Victor, **I want** to query any replicated lakehouse table and see when each row last changed in the source and when it was written to the lakehouse, **so that** I can inspect the data and time its arrival.

- **Priority:** Must · **Requirements:** FR6.1 · **Depends on:** US3.1

| ID | Acceptance criterion |
|---|---|
| AC4.2.1 | **Given** a replicated table, **when** I run a documented query, **then** I see its rows with every source column. |
| AC4.2.2 | ⚑ **Given** that query, **when** I look at the columns, **then** each row also carries two extra columns: the source change time and the lakehouse write time. |
| AC4.2.3 | ⚑ **Given** those two columns, **when** the comparison check computes its checksum (US4.4), **then** they are left out of it. |

### US4.3 — Check row counts and keys against the source

**As** Victor, **I want** a check that compares row counts and primary keys of each source table and its lakehouse table, **so that** I can see no row is missing or extra.

- **Priority:** Must · **Requirements:** FR7.1, FR7.2, FR7.4, FR7.5 · **Depends on:** US3.5

| ID | Acceptance criterion |
|---|---|
| AC4.3.1 | **Given** the generator stopped and the pipeline caught up, **when** I run the check, **then** it reports per table "match" or the count difference, and ends with an overall pass or fail. |
| AC4.3.2 | **Given** a key deliberately removed from a lakehouse table, **when** I run the check, **then** it fails and lists that key as present in the source only. |
| AC4.3.3 | **Given** a row deliberately added to a lakehouse table, **when** I run the check, **then** it fails and lists that key as present in the lakehouse only. |
| AC4.3.4 | **Given** changes still in flight, **when** I run the check, **then** it refuses to run and says why. |

### US4.4 — Check column values with a per-row checksum

**As** Victor, **I want** the check to compare a checksum of each row's values, **so that** a missed update (right key, old values) is caught.

- **Priority:** Must · **Requirements:** FR7.3 · **Depends on:** US4.3

| ID | Acceptance criterion |
|---|---|
| AC4.4.1 | **Given** identical tables, **when** I run the check, **then** every checksum matches and the check passes. |
| AC4.4.2 | **Given** one lakehouse value deliberately changed, **when** I run the check, **then** it fails and lists that key as having different values. |
| AC4.4.3 | ⚑ **Given** a NULL on one side and an empty string on the other, **when** I run the check, **then** the checksums differ. |
| AC4.4.4 | ⚑ **Given** the two extra change-time columns, **when** the checksum is computed, **then** they do not affect it. |

### US4.5 — Measure freshness by hand

**As** Victor, **I want** a written procedure to measure how long changes take to reach the lakehouse under load, **so that** I can judge the 1-minute promise myself.

- **Priority:** Must · **Requirements:** FR8.1, FR8.2, NFR1 · **Depends on:** US4.1, US4.2

| ID | Acceptance criterion |
|---|---|
| AC4.5.1 | ⚑ **Given** the generator at 1,000 changes per second across 4–10 tables, **when** I follow the procedure, **then** I measure the delay of at least 20 inserts and updates from their source change time to their lakehouse write time. |
| AC4.5.2 | **Given** those measurements, **when** I apply the freshness rule, **then** the result is recorded as pass or fail with the measured values. |
| AC4.5.3 | **Given** the procedure, **when** another person follows it on the same stack, **then** they get a result they can compare (same steps, same rule). |

### US4.6 — Keep up under sustained load

**As** Victor, **I want** freshness to hold after 10 minutes at full load, **so that** I know the pipeline keeps up rather than falling behind.

- **Priority:** Must · **Requirements:** NFR3, NFR1 · **Depends on:** US4.5

| ID | Acceptance criterion |
|---|---|
| AC4.6.1 | ⚑ **Given** the generator at 1,000 changes per second for 10 minutes, **when** I measure a fresh sample of at least 20 inserts and updates at the end, **then** it meets the freshness rule. |
| AC4.6.2 | **Given** that run, **when** the generator is stopped and the pipeline has caught up, **then** the comparison check passes for every table. |

---

## 5 — Operate

### US5.1 — Start everything with one command

**As** Olga, **I want** one documented command to start the whole local stack, submit the pipeline and run a smoke check, **so that** the demo starts reliably.

- **Priority:** Must · **Requirements:** FR9.1, NFR8 · **Depends on:** none (first story of the walking skeleton)

| ID | Acceptance criterion |
|---|---|
| AC5.1.1 | **Given** a clean machine with Docker and the repository, **when** I run the command, **then** PostgreSQL, Kafka, Flink and the lakehouse start and the pipeline is submitted. |
| AC5.1.2 | **Given** the stack started, **when** the smoke check runs, **then** a row written to PostgreSQL appears in its lakehouse table and the command reports success. |
| AC5.1.3 | **Given** a component that fails to start, **when** the command runs, **then** it stops with a message naming the component. |
| AC5.1.4 | **Given** the repository, **when** I look at the stack definition, **then** every component and connector version is pinned. |

### US5.2 — Restart the pipeline without losing or duplicating data

**As** Olga, **I want** to stop and restart the pipeline mid-load without loss or duplicates, **so that** a restart is safe.

- **Priority:** Must · **Requirements:** NFR4 · **Depends on:** US3.5

| ID | Acceptance criterion |
|---|---|
| AC5.2.1 | **Given** the generator running, **when** I stop the pipeline for 1 minute and start it again, **then** it resumes from saved state. |
| AC5.2.2 | **Given** that restart, **when** the generator is stopped and the pipeline has caught up, **then** the comparison check passes for every table. |
| AC5.2.3 | **Given** the pipeline is killed abruptly (not stopped cleanly), **when** it restarts, **then** AC5.2.2 still holds. |

### US5.3 — See failures in the logs

**As** Olga, **I want** every refusal, manual-handling report and pipeline error written to the logs with its table, **so that** I can diagnose problems without a dashboard.

- **Priority:** Must · **Requirements:** NFR9 · **Depends on:** US1.2

| ID | Acceptance criterion |
|---|---|
| AC5.3.1 | **Given** any refusal (US1.2, US1.3, US1.4, US1.6), **when** it happens, **then** one log line names the table or entry and the reason. |
| AC5.3.2 | **Given** a pipeline error while writing a table, **when** it happens, **then** the log names the table and the error. |
| AC5.3.3 | **Given** the README, **when** I look for where logs are, **then** it says how to read them. |

### US5.4 — Run on one 16 GB machine

**As** Olga, **I want** the full stack and the generator at target rate to fit on my 16 GB machine, **so that** the demo runs without cloud spend.

- **Priority:** Must · **Requirements:** NFR5 · **Depends on:** US4.1

| ID | Acceptance criterion |
|---|---|
| AC5.4.1 | **Given** the stack plus the generator at 1,000 changes per second, **when** it runs for 10 minutes, **then** no container is restarted for lack of memory. |
| AC5.4.2 | **Given** the stack definition, **when** I look at it, **then** each container has a memory limit and the limits add up to less than 16 GB. |

### US5.5 — Keep code quality enforced by the build

**As** Olga, **I want** the build to enforce formatting, static checks, coverage and no secrets, **so that** `master` stays runnable and safe to share.

- **Priority:** Must · **Requirements:** NFR6, NFR7, NFR8 · **Depends on:** none

| ID | Acceptance criterion |
|---|---|
| AC5.5.1 | **Given** a change, **when** GitHub Actions runs the Maven build, **then** it fails if formatting, the static checker or the tests fail, or line coverage is below 80% (excluding generated and start-up / wiring code). |
| AC5.5.2 | **Given** the repository, **when** I search it, **then** no credential is committed; connection settings come from the environment or an untracked local file. |
| AC5.5.3 | **Given** the build files and stack definition, **when** I read them, **then** every dependency and image version is pinned. |

### US5.6 — Compact a lakehouse table on demand

**As** Olga, **I want** a documented command that compacts a lakehouse table's small files, **so that** queries stay fast during a long demo.

- **Priority:** Should · **Requirements:** FR9.2 · **Depends on:** US3.5

| ID | Acceptance criterion |
|---|---|
| AC5.6.1 | **Given** a lakehouse table with many small files after a load run, **when** I run the command, **then** the number of data files drops. |
| AC5.6.2 | **Given** compaction while the pipeline runs, **when** the generator is then stopped and the pipeline has caught up, **then** the comparison check passes. |
| AC5.6.3 | **Given** a table name that does not exist, **when** I run the command, **then** it stops with a message naming the table. |

### US5.7 — Follow a README to run the demo

**As** Victor, **I want** a README that explains the architecture and how to run the demo, the check and the freshness measurement, **so that** I can reproduce the result without help.

- **Priority:** Should · **Requirements:** FR9.3 · **Depends on:** US5.1, US4.3, US4.5

| ID | Acceptance criterion |
|---|---|
| AC5.7.1 | **Given** a clean machine, **when** I follow the README alone, **then** I start the stack, register a table, run the check and measure freshness. |
| AC5.7.2 | **Given** the README, **when** I read the architecture section, **then** it shows how a metadata entry becomes a replicated table. |
| AC5.7.3 | **Given** the README, **when** I look for the manual procedures, **then** it covers non-additive column changes (US3.7) and compaction (US5.6). |

---

## Dependencies

```mermaid
flowchart LR
  US5.1 --> US1.1 --> US2.1 --> US3.1
  US3.1 --> US3.2 & US3.3 & US3.4
  US3.2 & US3.3 --> US3.5
  US3.5 --> US4.3 --> US4.4
  US5.1 --> US4.1 --> US4.5 --> US4.6
  US3.1 --> US4.2 --> US4.5
  US1.1 --> US1.2 & US1.3 & US1.4 & US1.5
  US1.5 --> US1.6
  US2.1 --> US1.7
  US5.2 --> US1.8
  US3.5 --> US3.6 & US3.7 & US5.2 & US5.6
```

Text fallback: US5.1 (start) → US1.1 (register) → US2.1 (copy) → US3.1 (inserts) → US3.2 / US3.3 / US3.4 → US3.5 (many tables) → verification (US4.3 → US4.4) and operation (US5.2, US5.6, US3.6, US3.7). Load and freshness: US5.1 → US4.1 → US4.5 → US4.6, with US4.2 feeding US4.5. Refusals US1.2–US1.5 depend on US1.1; US1.6 on US1.5; US1.7 on US2.1; US1.8 on US5.2.

Walking skeleton (team-practices.md): US5.1 + US1.1 + US2.1 + US3.1–US3.3 for one table. The onboarding experiment that picks US1.7 or US1.8 runs before it.

## INVEST notes

- **Independent:** each story has its own end-to-end check; dependencies are on capabilities delivered earlier in the journey, not on shared unfinished work.
- **Small:** one behaviour per story (Q4). The largest, US3.5 and US4.6, reuse the generator and the check rather than adding new parts.
- **Testable:** every criterion is Given/When/Then with an observable result. Most use the comparison check or the freshness rule as their oracle.
- **Valuable:** US5.5 is a platform story with no end-user behaviour. It is kept because the team's practices make the build gate part of "done".

## Sources

- Initial description [desc]; workflow-selected scope `mvp` [scope]
- `inception/requirements-analysis/requirements.md` (FR1–FR9, NFR1–NFR9)
- `inception/practices-discovery/team-practices.md`
- `inception/user-stories/user-stories-questions.md` (Q1–Q4, confirmed summary for the ⚑ criteria) [Q1] [Q2] [Q3] [Q4]

## Assumptions & Open Questions

- [assumption] "Up to 100,000 rows" bounds the initial copy inside the 2-minute onboarding target (⚑ AC1.7.1, AC1.8.3); larger tables may take longer.
- [assumption] The generator's ±5% rate tolerance (AC4.1.1) is acceptable for measurements.
- Open: the onboarding experiment selects US1.7 or US1.8.
