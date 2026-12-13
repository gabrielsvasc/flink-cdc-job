# Tech Stack Decisions — u1-walking-skeleton

These choices hold for the whole project, because every later unit builds on the skeleton's stack. Exact versions are not fixed here. Code Generation checks their compatibility and pins them (NFR8.1–NFR8.3). The library documentation service could not be reached while this was written, so the version lines below are checked then.

## Runtime stack

| Layer | Choice | Why | Alternatives rejected |
|---|---|---|---|
| Source database | PostgreSQL, with logical replication (`pgoutput`) | Fixed by the project (C-T1) | — |
| Change capture | Debezium PostgreSQL connector on Kafka Connect | The change-event envelope in C3 is Debezium's. It supports copying a table while it keeps streaming (incremental snapshot through a signal table, functional-design Q1) | Flink CDC source (bypasses Kafka, which is part of the required stack) |
| Messaging | Apache Kafka, one broker without ZooKeeper (KRaft) | Fixed stack; a single broker fits 16 GB | Multi-broker (memory) |
| Schemas | Confluent Schema Registry, Avro | Contract Design Q1 and Q5 (an accepted, source-available exception) | Apicurio (kept as fallback) |
| Processing | Apache Flink 1.20, one job manager and one task manager | Q2: the final 1.x line, with the longest connector support | Flink 2.x (connector maturity) |
| Lakehouse table format | Apache Iceberg, with the Flink Iceberg sink in upsert mode keyed by the primary key | Fixed stack; upserts by key implement BR3.1–BR3.3 | — |
| Lakehouse catalog | Iceberg REST catalog service | Q1: closest to a real lakehouse | JDBC catalog in PostgreSQL; file-system catalog |
| Object storage | MinIO (S3-compatible) | Q1: holds data files and the job's saved state | Local volume only |
| Query (BR5.2) | Flink SQL client, against the REST catalog | Already in the stack; no extra engine | Trino or Spark (memory and an extra container) |
| Orchestration | Docker Compose | team.md, Deployment | — |

## Build and code

| ID | Item | Choice | Source |
|---|---|---|---|
| — | Language | Java 17 (Q3) | constraint C-T3 |
| — | Build | Maven multi-module: common, job, control tool, generator, checker (units-generation Q2) | team.md |
| NFR7.1 | Formatter | A Google-style Java formatter, checked in the build; a formatting change fails the build | NFR7, team.md Code Style |
| NFR7.2 | Static checker | Checkstyle, blocking in the build | NFR7, team.md Code Style |
| NFR7.3 | Coverage | JaCoCo, at least 80% line coverage, excluding generated and start-up/wiring code | NFR7, team.md Testing Posture |
| NFR7.4 | CI | GitHub Actions runs the full Maven build, which must pass before landing on `master` | NFR7, team.md Way of Working |
| NFR8.1 | Image versions | Every image uses an exact version tag; no `latest` | NFR8, project.md Mandated |
| NFR8.2 | Dependency versions | Every Maven dependency and plugin uses an exact version, managed in the parent build; no ranges | NFR8, project.md Mandated |
| NFR8.3 | Pin check | A build check fails on any unpinned image or dependency version (BR7.3) | NFR8, rules.md BR7.3 |
| — | Tests | JUnit 5 for unit tests; integration and end-to-end tests run against the Docker stack (Testcontainers or the Compose stack) | team.md Testing Posture |

## Sources

- `inception/requirements-analysis/requirements.md` (NFR7, NFR8, constraints)
- `inception/contract-design/contract-summary.md` (C3, C4, licence note), `contract-design-questions.md` [Q1] [Q5]
- `inception/units-generation/units-generation-questions.md` [Q2]
- `aidlc/spaces/default/memory/team.md`, `project.md`
- `construction/u1-walking-skeleton/functional-design/functional-design-questions.md` [Q1]
- `construction/u1-walking-skeleton/nfr-requirements/nfr-requirements-questions.md` [Q1] [Q2] [Q3] [Q4]

## Assumptions & Open Questions

- [assumption] The Flink Iceberg connector supports Flink 1.20 and upsert mode keyed by identifier fields. To be confirmed in Code Generation, since the documentation service was unavailable.
- [assumption] Debezium's incremental snapshot works with the chosen PostgreSQL version and a signal table in the source database.
