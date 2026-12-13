# Infrastructure Design — u1-walking-skeleton — Questions

Context: everything runs in one local Docker Compose stack (team.md, Deployment). There is no cloud, staging or production. The NFR Design review left two Major points that the infrastructure settles:

- tables registered later must be ones the setup user can publish and grant
- the Flink task manager needs its own container health check

## Q1. [Platform] Who owns the source tables the pipeline can capture?

A. Every source table, the starter one and any added later by the generator (U4), is created by `cdc_setup` from the project's own schema scripts. If a registered table is not owned by `cdc_setup`, the capture step refuses it with exit code 2 and names the owner. Data is synthetic, so the project owns every table (recommended)
B. `cdc_setup` is made a member of every table owner's role, so it can publish and grant tables it did not create
C. Not yet defined
X. Other (please specify)

[Answer]: A

## Q2. [Platform] What does GitHub Actions run before a change lands on `master`?

A. The Maven build with formatter, static checks, unit tests, coverage, and integration tests against single containers (PostgreSQL, Kafka). The full-stack check (`bash scripts/verify.sh`) runs locally before merging and is recorded in the pull request (recommended)
B. The same, plus the full stack and `bash scripts/verify.sh` on the CI runner every time. This is slower, and the runner's memory is near the 10 GB stack
C. Not yet defined
X. Other (please specify)

[Answer]: A

## Q3. [Platform] How is the Flink task manager's health checked?

A. Its container health check asks the job manager's REST interface whether this task manager is registered with free slots (recommended)
B. Its health check only checks that the task manager process is alive
C. Not yet defined
X. Other (please specify)

[Answer]: A

## Consolidated Summary Confirmation

- **Table ownership (Q1):**
  - `cdc_setup` creates every source table from the project's schema scripts
  - the capture step refuses a registered table that `cdc_setup` does not own, with exit code 2, naming the owner
  - the capture tool's table list is updated together with the publication when a table is added
- **CI (Q2):**
  - GitHub Actions runs the Maven build: formatter, Checkstyle, the pin, port, memory and secret checks, unit tests, JaCoCo 80%, and integration tests against single PostgreSQL and Kafka containers
  - `bash scripts/verify.sh` runs locally before merging, and its result is noted in the pull request
- **Task manager health (Q3):** the health check asks the job manager whether this task manager is registered and offering its slots. Slots in use by the running job still count as healthy, so the check does not fail while the job runs
- **Defaults (correct any of them):**
  - **Images:**
    - official upstream images, each pinned to an exact tag: PostgreSQL, Apache Kafka (KRaft), Debezium Connect, Confluent Schema Registry, Apache Flink, an Iceberg REST catalog, MinIO
    - our job is built as a jar and submitted to the Flink cluster, with its connector jars added in a small image built from the pinned Flink image
  - **Volumes:** named volumes for PostgreSQL, Kafka and MinIO. A `reset` removes them, which loses nothing of value
  - **MinIO:** a one-shot setup container creates the buckets `cdc-warehouse` (data files) and `cdc-state` (saved job state)
  - **Monitoring:** there are no metrics stack or alerts. The signals are health checks, structured logs, command output and the smoke check's timings
  - **Deployment:**
    - `scripts/up.sh` builds from `master` and starts the stack, then `cdc-control start` runs, then the smoke check
    - rollback means checking out the previous tag, rebuilding and recreating the containers
    - releases are git tags such as `v0.1.0`

Does this all look correct before I generate the artifact?

- Looks correct
- Request changes

[Answer]: Looks correct
