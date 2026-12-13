# Domain Design — Questions

Context: requirements.md (FR1–FR9, NFR1–NFR9) and stories.md (US1.1–US5.7). The stack is fixed: PostgreSQL → Kafka → Flink → Iceberg (constraint-register.md C-T1–C-T3). These questions decide the building blocks we write code for and who owns what. Infrastructure (PostgreSQL, Kafka, Flink, Iceberg) is a dependency of components, not a component.

## Q1. [Architect] Where do metadata entries live, and how does the running pipeline learn about a change?

Context: this is the core of "a table is metadata, not a job" (FR1.2) and decides how onboarding while running (US1.7) can work.

A. A metadata table in PostgreSQL, itself captured through Kafka like any other table, so the running job receives entry changes as a stream (recommended: one mechanism for data and metadata; onboarding needs no file deploy)
B. A YAML file in the repository, read by the job at start-up (simple; any change needs a restart, so US1.7 cannot work)
C. A Kafka topic written by a small registration command (no extra table; entries are harder to inspect and edit)
D. Not yet defined
X. Other (please specify)

[Answer]: B

## Q2. [Architect] How does capture of a newly registered table start (including copying its existing rows, US2.1)?

A. A capture controller we write: on a new entry it validates the source table (key, types), adds it to the capture set and requests a copy of its existing rows; the change capture tool then streams it (recommended: refusals happen before any data moves)
B. Capture every table in the source schema all the time; the Flink job keeps only registered ones (no controller; but existing rows of a table registered later are not re-copied, and unregistered data flows through Kafka)
C. Not yet defined
X. Other (please specify)

[Answer]: A

## Q3. [Architect] How is the Flink job split into building blocks?

A. Two components: a change router (reads metadata and change events, routes each event to its table, checks schema and refusals) and a lakehouse writer (creates lakehouse tables, applies inserts / updates / deletes, adds the two change-time columns) (recommended: routing rules and lakehouse writing change for different reasons and are tested separately)
B. One component: the replication job does everything
C. Not yet defined
X. Other (please specify)

[Answer]: A

## Q4. [Architect] How are the demo tools grouped?

Context: the generator (US4.1), the comparison check (US4.3, US4.4), the compaction command (US5.6) and the one-command start with smoke check (US5.1).

A. Three components: load generator, consistency checker (counts, keys, checksums, freshness helper), and operations commands (start, smoke check, compaction) (recommended: each has a distinct user and change rate)
B. One demo toolkit component holding all of them
C. Each tool its own component (four or five)
D. Not yet defined
X. Other (please specify)

[Answer]: A

## Q5. [Architect] With entries in a YAML file read at start-up, how does a new table get picked up?

Context: Q1 (B) means a running job cannot see a new entry without restarting, so live onboarding (US1.7, Should) is ruled out and the onboarding experiment the scope sequenced first no longer decides anything. The Must promise (no new job, no redeploy, no code change, FR1.2) still holds if a restart is enough. The fallback story US1.8 asks for that restart to be automatic and finish within 2 minutes (NFR2).

A. Automatic: a watcher notices the file changed, has the capture controller validate the new entry, and restarts the job from saved state (US1.8 becomes the onboarding path; US1.7 is dropped; the experiment is no longer needed)
B. Manual: I edit the file and run one documented restart command; the job resumes from saved state (simplest; US1.7 and US1.8 both dropped; the onboarding bound is measured from the restart command)
C. Keep the YAML file for now, but still run the experiment; if live pick-up turns out to be easy, switch to a streamed metadata table later
D. Not yet defined
X. Other (please specify)

[Answer]: B

## Consolidated Summary Confirmation

- Metadata: entries live in a YAML file in the repository, read when the job starts (Q1)
- Onboarding: edit the file, run one documented restart command, and the job resumes from saved state. Live onboarding (US1.7) and automatic restart (US1.8) are dropped, and the onboarding experiment is no longer needed. The 2-minute onboarding bound is measured from the restart command (Q5)
- Capture: a capture controller validates each entry (primary key, supported types, refusals) before any data moves, adds the table to capture and requests a copy of its existing rows (Q2)
- Flink job: two components, a change router (reads metadata and change events, routes them, checks schema) and a lakehouse writer (creates tables, applies inserts, updates and deletes, adds the two change-time columns) (Q3)
- Tools: three components, a load generator, a consistency checker (counts, keys, checksums, freshness helper) and operations commands (start, smoke check, compaction, the restart command) (Q4)
- Infrastructure (PostgreSQL, Kafka with the change-capture tool, Flink, Iceberg) is a dependency of these components, not a component

Does this all look correct before I generate the artifact?

- Looks correct
- Request changes

[Answer]: Looks correct
