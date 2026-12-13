# Infrastructure Specification — u1-walking-skeleton

There is no cloud account, VPC or IAM: the whole system is one local Docker Compose stack (team.md, Deployment; budget: free and open-source only). Cost is zero. Exact image tags are pinned in Code Generation (NFR8.1).

## Deployment

| Facet | Choice | Rationale |
|---|---|---|
| Compute model | Containers in one Docker Compose project (`compose.yaml`) | team.md: local Docker only, one machine |
| Networking | One internal Compose network. Published ports bind to `127.0.0.1` only | NFR6.1 |
| Storage | Named volumes `pg-data`, `kafka-data` and `minio-data`. MinIO buckets: `cdc-warehouse` for Iceberg data files and `cdc-state` for saved job state | NFR4.1, NFR4.2; recreating volumes loses nothing of value (synthetic data) |
| Environments | One local environment. There is no staging or production | team.md, Deployment |
| IaC approach | `compose.yaml` plus SQL init scripts and a one-shot setup container, all in the repository | Reproducible from `master` |
| Sizing | `mem_limit` on every service, totalling 10 GB, with a build check that fails above 12 GB | NFR5.1 |
| Secrets | Environment variables from the untracked `.env`, with names listed in `.env.example` | NFR6.2 |

## Infrastructure Services

| Service | Role | Configuration | Notes |
|---|---|---|---|
| `postgres` | Source database | Official PostgreSQL image, 1 GB. `wal_level=logical`, `max_replication_slots=4`, `max_wal_senders=4`. An init script creates `cdc_setup`, `cdc_capture` and `cdc_checker` and the `cdc_control` schema | Health check: `pg_isready`. The superuser is used only by the init script |
| `kafka` | Message broker | Apache Kafka image in KRaft mode, a single node, 1.5 GB. Replication factor 1. Change topics have 1 partition and 7-day retention | Health check: broker metadata request |
| `connect` | Change capture | Our image, built from the pinned Debezium Connect image (Kafka Connect plus the PostgreSQL connector), with the pinned Confluent Avro converter jars added (C4), 1.5 GB. Connects to PostgreSQL as `cdc_capture`. The password is read from the worker's environment through a config provider. Publication auto-creation is off | Health check: `GET /connectors`. The connector is registered and updated by `cdc-control` |
| `schema-registry` | Avro schemas | Confluent Schema Registry image, 0.5 GB. BACKWARD compatibility by default (C4) | Health check: `GET /subjects` |
| `jobmanager` | Flink control | Our image, built from the pinned Flink image. It adds the Iceberg Flink runtime with the Iceberg AWS bundle (S3FileIO for data files), the Kafka connector, the Avro and Confluent registry formats, and the `flink-s3-fs-hadoop` plugin, which saves state to MinIO. 1 GB. Saved state goes to `s3://cdc-state/checkpoints` | Health check: `GET /overview` |
| `taskmanager` | Flink processing | Same image, 3 GB. 2 slots. On-disk state store, with working memory capped by managed memory | Health check: asks the job manager's `/taskmanagers` whether this task manager is registered and offers its slots. Slots in use count as healthy |
| `iceberg-rest` | Lakehouse catalog | An Iceberg REST catalog image, 0.5 GB. Warehouse `s3://cdc-warehouse` | Health check: `GET /v1/config` |
| `minio` | Object storage | MinIO image, 1 GB | Health check: `/minio/health/live` |
| `minio-setup` | One-shot setup | MinIO client, 128 MB: creates the `cdc-warehouse` and `cdc-state` buckets, then exits | Runs before the Flink and catalog services start |
| `tools` | Our CLIs (on demand) | Our image, built with Java 17 and the `cdc-control`, smoke check and checker jars, 512 MB. Started with `docker compose run --rm tools <command>`, under the Compose profile `tools`, so `up` does not start it | Runs on the internal network, so every internal hostname (`kafka:9092`, `minio:9000`, `iceberg-rest:8181`) resolves. With it and `minio-setup`, the limits total 10.6 GB, inside the 12 GB check |

Single-broker settings: Kafka Connect's internal topics (configs, offsets, status) and Schema Registry's `_schemas` topic are created with replication factor 1, and so is Kafka's own offsets topic. The Connect password comes from Kafka Connect's built-in environment-variable config provider (`EnvVarConfigProvider`).

Health-check tooling: where an image has no `curl` or `wget`, its health check uses a tool already in the image, or a small check binary copied into our derived image. Each choice is confirmed in Code Generation.

## Lakehouse read path (smoke check, checker, query)

- **Smoke check and checker (U5):** they read the lakehouse table in Java through the Iceberg API. The REST catalog client loads the table, and S3FileIO reads the data files from MinIO. Both run in the `tools` container, so the MinIO endpoint the catalog hands out (`http://minio:9000`) resolves. No query engine is needed.
- **Documented query (BR5.2, WF5b):** `docker compose exec jobmanager ./bin/sql-client.sh -f /opt/cdc/query.sql`, or the interactive SQL client, against an Iceberg catalog named `lake`, defined in the client's init file. This settles the query engine that `components.md` left open, for U1: the Flink SQL client, with no extra service.

## Networking

| Service | Internal address | Host port (127.0.0.1 only) | Why on the host |
|---|---|---|---|
| `postgres` | `postgres:5432` | 5432 | Inspection with a local SQL client |
| `kafka` | `kafka:9092` (internal listener) | 29092 (separate `HOST` listener that advertises `localhost:29092`) | Debugging only. Our tools use the internal listener |
| `connect` | `connect:8083` | 8083 | REST inspection |
| `schema-registry` | `schema-registry:8081` | 8081 | REST inspection |
| `jobmanager` | `jobmanager:8081` | 8082 | Flink web UI |
| `iceberg-rest` | `iceberg-rest:8181` | none | Reached only inside the network |
| `minio` | `minio:9000` (S3), `minio:9001` (console) | 9001 | Console only |

All our commands run inside the network, in the `tools` container. The host needs only Docker and the repository.

## Start order

`depends_on` with `condition: service_healthy`, except where noted:

1. `postgres`, `kafka` and `minio` start first.
2. `schema-registry` waits for `kafka`. `minio-setup` waits for `minio`, with `condition: service_completed_successfully` for the services that depend on it.
3. `connect` waits for `kafka`, `schema-registry` and `postgres`. `iceberg-rest` waits for `minio-setup`.
4. `jobmanager` waits for `minio-setup` and `iceberg-rest`. `taskmanager` waits for `jobmanager`.
5. `tools` runs on demand, after `up.sh` reports every service healthy.

## Disk

The named volumes are expected to stay under 20 GB in total for the demo, given the 7-day topic retention at the U6 load and small saved states. `verify.sh` prints the volume sizes. A `reset` frees them.

## Table ownership and capture (resolves the NFR Design review's Major points)

- `cdc_setup` creates every source table from the project's schema scripts: the starter `orders` table now, and the generator's tables in U4.
- The capture step checks ownership. A registered table that `cdc_setup` does not own is refused with exit code 2, naming the owner (Q1).
- When a table is added, `cdc-control` updates three things in this order:
  1. it adds the table to the publication
  2. it grants `SELECT` to `cdc_capture`
  3. it updates the connector's table list through the Connect REST interface, then inserts the copy request into the signal table

## Shared Infrastructure

Every later unit (U2–U6) uses this stack. U1 owns it.

| Shared Resource | Owner Unit | Consumer Units | Access Boundary |
|---|---|---|---|
| Compose stack (`compose.yaml`) | U1 | U2–U6 | Later units add settings or services through reviewed changes. Memory limits stay within 12 GB |
| PostgreSQL `cdc_control` schema | U1 (with U2 for the registration rules) | U2, U5 | C2 contract |
| Kafka topics and Schema Registry | U1 | U3, U5 | C3, C4 contracts |
| Iceberg catalog and warehouse | U1 | U3, U5, U6 | C5 contract; the checker is read-only |

## Sources

- `construction/u1-walking-skeleton/nfr-design/*.md`, `nfr-design/reviews/review-01.md` (Major points)
- `construction/u1-walking-skeleton/nfr-requirements/tech-stack-decisions.md`
- `construction/u1-walking-skeleton/functional-design/functional-spec.md` (WF1 start, WF3 capture step, WF5 smoke check, integration points)
- `inception/domain-design/components.md` (component ownership behind the shared-infrastructure table)
- `inception/contract-design/contract-summary.md` (C2–C5)
- `aidlc/spaces/default/memory/team.md` (Deployment), `project.md`
- `construction/u1-walking-skeleton/infrastructure-design/infrastructure-design-questions.md` [Q1] [Q3] and the confirmed summary

## Assumptions & Open Questions

- [assumption] A maintained Iceberg REST catalog image that can use MinIO exists at a pinnable tag. This is confirmed in Code Generation.
