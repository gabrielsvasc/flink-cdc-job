# NFR Design — u1-walking-skeleton — Questions

Context: the quality requirements are set. These questions settle the design choices they leave open. The architecture review of the requirements raised one Major point: the capture user needs more than read access, because the capture publication must change when a table is added (BR2.2) and the copy is requested through a signal table. Q1 settles who owns what.

## Q1. [Architect] Who owns the capture publication and the signal table, and what rights does the capture user get?

A. The control tool, connecting as the setup user, owns the publication and adds each new table to it (BR2.2). The signal table sits in the `cdc_control` schema, owned by the setup user. The capture user gets replication rights, read access to captured tables and insert rights on the signal table only, so it never changes the publication itself (recommended)
B. The capture user owns the publication and lets the capture tool create and extend it. This is simpler, but the capture user needs ownership rights on every captured table
C. Not yet defined
X. Other (please specify)

[Answer]: A

## Q2. [Architect] How does the job keep its saved state?

A. In memory on the task manager, saved to MinIO at each 10-second commit. The skeleton's state is small (open commits and topic positions), so this fits the 3 GB task manager (recommended)
B. In an on-disk store on the task manager, saved to MinIO. This handles large state, but costs disk and tuning nobody needs yet
C. Not yet defined
X. Other (please specify)

[Answer]: B

## Q3. [Architect] What size limits apply when the metadata file is read (NFR6.6)?

A. The file is at most 1 MB, YAML anchors may expand at most 50 times, and nesting goes at most 20 levels deep. Anything over a limit is refused with exit code 2 and the limit named (recommended)
B. Only the 1 MB file-size limit
C. Not yet defined
X. Other (please specify)

[Answer]: A

## Consolidated Summary Confirmation

- **Rights (Q1):**
  - The control tool, as the setup user, owns the capture publication. The publication lists tables explicitly, never all tables, and the tool adds each new table to it (BR2.2)
  - The signal table lives in the `cdc_control` schema, is owned by the setup user and is itself in the publication
  - The capture user gets replication rights, read access to the captured tables, and insert rights on the signal table only
  - The checker user is read-only
- **Saved state (Q2):**
  - The job keeps state in an on-disk store on the task manager and saves it to MinIO at each 10-second commit, with exactly-once commits
  - The store uses part of the task manager's 3 GB limit, with its working memory capped by Flink's managed memory. The last 3 saved states are kept, and the latest one survives a job stop
- **Metadata file limits (Q3):** the file is at most 1 MB, anchors expand at most 50 times, and nesting is at most 20 levels deep. A file over any limit is refused with exit code 2, naming the limit
- **Defaults (correct any of them):**
  - **Reliability:**
    - when the job fails, it restarts from saved state up to 3 times, 10 seconds apart (BR6.5)
    - the capture tool keeps its replication slot and its own positions in Kafka, so a restart resumes where it stopped
    - every container has a health check
  - **Performance:**
    - the table copy runs in chunks of 1,024 rows
    - the job runs with parallelism 2
    - each topic has 1 partition in the skeleton
  - **Observability:**
    - our code logs one JSON object per line, with the fields `ts`, `level`, `component`, `entry`, `table`, `outcome` and `reason`
    - settings marked secret print as `***`
  - **Security:**
    - every port is bound to `127.0.0.1`
    - a secret-scanning step and a pin check run in the Maven build
  - **Logical components:**
    - PostgreSQL, Kafka, Kafka Connect with the capture tool, Schema Registry, the Flink job manager and task manager, the REST catalog, MinIO
    - our control tool, job and smoke check
    - each is listed with its failure domain and what breaks when it is down

Does this all look correct before I generate the artifact?

- Looks correct
- Request changes

[Answer]: Looks correct
