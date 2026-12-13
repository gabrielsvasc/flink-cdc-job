# Contract Design — Questions

Context: six units in one repository (unit-of-work.md). Units talk through shared files and data, not network APIs. The boundaries to pin are:

- the metadata YAML file (written by the engineer, read by the job and the control tool);
- the registration records (control schema);
- the change events on Kafka (from the change-capture tool to the job);
- the lakehouse table layout, including the change-time columns (from the job to the checker and to queries);
- the demo source tables (from the generator to the pipeline);
- the command-line tools used by the operator and the viewer.

Unless you say otherwise, each source table gets its own Kafka topic, which is the change-capture tool's default.

## Q1. [Architect] What shape do change events on Kafka take?

Context: this also settles how the job learns a table's columns and types (the domain-design review's open point on schema flow).

A. JSON with the table's schema embedded in every event; the job reads columns and types from the event itself (recommended: no extra service, self-describing, fine at 1,000 changes per second locally)
B. Avro with a schema registry (adds a container; smaller messages; closer to production setups)
C. JSON without schema; the job reads columns from PostgreSQL at start-up (smallest events; a column change is invisible until a restart)
D. Not yet defined
X. Other (please specify)

[Answer]: B

## Q2. [Architect] How are contract changes managed?

A. Every contract carries a version number (for example `version: 1` in the YAML file and the check report). Additive changes are safe because readers ignore unknown fields. A breaking change updates every consumer in the same commit, which works because everything is in one repository (recommended)
B. No version numbers; one repository and one build catch breakage
C. Not yet defined
X. Other (please specify)

[Answer]: A

## Q3. [Quality engineer] What do the command-line tools return?

Context: the checker, the start and smoke command, the restart command and compaction are run by people and by end-to-end checks.

A. Exit code 0 for success and non-zero for failure (with distinct codes for "refused" and "error"), a human-readable summary, and a JSON report file for the checker and freshness results (recommended: end-to-end checks can assert on it)
B. Exit code plus human-readable text only
C. Not yet defined
X. Other (please specify)

[Answer]: A

## Q4. [Architect] When the job cannot reach Kafka or cannot write to the lakehouse, what happens?

Context: data or schema problems with one table already stop only that table (US3.6, US3.7). This question is about infrastructure failures.

A. The whole job fails and restarts from saved state with bounded retries (for example 3 attempts, 10 seconds apart), then stops with a logged error. Nothing is skipped, so nothing is lost (recommended: matches US5.2's "no loss")
B. Skip the failing writes and log them
C. Not yet defined
X. Other (please specify)

[Answer]: A

## Q5. [Architect] Which schema registry?

Context: Q1 chose Avro with a schema registry. The team's rules allow free and open-source tools only, and the whole stack must fit in 16 GB with pinned versions.

A. Apicurio Registry (Apache 2.0 licence; offers a Confluent-compatible API, so the standard Avro converters work; in-memory storage is enough for a local demo) (recommended: open source, fits the budget rule)
B. Confluent Schema Registry (the most common choice; free to use, but under the Confluent Community License, which is source-available rather than open source)
C. Not yet defined
X. Other (please specify)

[Answer]: B

## Consolidated Summary Confirmation

- Change events: Avro with Confluent Schema Registry, one Kafka topic per source table. The job learns each table's columns and types from the registered schema, which settles how the schema reaches the job (Q1, Q5)
- Licence note: Confluent Schema Registry is free to use but source-available (Confluent Community License), not open source. Choosing it is an accepted exception to "free and open-source tools only"; the cost is still zero (Q5)
- Versioning: every contract carries a version number. Additive changes are safe and readers ignore unknown fields. A breaking change updates every consumer in the same commit (Q2)
- Command-line tools: exit code 0 for success, distinct non-zero codes for "refused" and "error", a readable summary, and a JSON report for the checker and freshness results (Q3)
- Infrastructure failures: the job fails and restarts from saved state with bounded retries (3 attempts, 10 seconds apart), then stops with a logged error. Nothing is skipped (Q4)
- Contracts to write: metadata YAML file, registration records, change events, schema registry subjects, lakehouse table layout, demo source tables, command-line tools

Does this all look correct before I generate the artifact?

- Looks correct
- Request changes

[Answer]: Looks correct
