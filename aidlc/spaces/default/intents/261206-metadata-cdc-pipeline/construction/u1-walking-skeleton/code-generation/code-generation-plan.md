# Code Generation Plan — u1-walking-skeleton

## Summary

- Builds: the walking skeleton. A pinned Docker Compose stack, a Maven multi-module build with its gates, the metadata parser, the capture controller, the Flink CDC job, the `cdc-control start` / `restart` / `smoke` commands and the verification script.
- Touches: `pom.xml`, `cdc-common/`, `cdc-control/`, `cdc-job/`, `cdc-buildcheck/`, `docker/`, `compose.yaml`, `config/tables.yaml`, `scripts/`, `.github/workflows/build.yml`, `.env.example`, `README.md`
- Tests: 1 end-to-end check (`scripts/verify.sh`), about 60 unit tests across 10 components, and 3 integration tests (PostgreSQL in a container, plus a local HTTP stub for the registry and Connect)

## Context

- **Testing Contract:** `custom`. For each piece of work we first write the end-to-end check that proves its behaviour, then implement the code, then write and run the unit tests for each layer before moving on. Coverage floor: 80% line coverage, excluding generated and wiring code, checked by Build and Test on the full suite. CI must pass before merge.
- **Toolchain:**
  - this machine has Docker but no Maven, and its Java is 27, not the project's 17
  - every local Maven run therefore goes through `scripts/mvn.sh`, which runs the pinned image `maven:3.9.9-eclipse-temurin-17` with the repository mounted and a named `m2` cache volume
  - CI uses `actions/setup-java` with Temurin 17 and Maven directly
- **Package root:** `dev.cdc`, with groupId `dev.cdc` and version `0.1.0-SNAPSHOT`.
- **Brought files:** `.gitignore` and `.mcp.json` are the person's and are left as they are. Ignoring `.env` needs a `.gitignore` line, so Step 3 appends `.env` and `target/`, and nothing else. This is the one change to a brought file, named here because the build cannot meet NFR6.2 without it.

## Pinned versions (NFR8)

Each version is checked to exist when Step 2 is built. A tag that does not exist is replaced by the closest existing patch of the same line and recorded in `code-summary.md`.

| Component | Pin |
|---|---|
| PostgreSQL image | `postgres:16.4` |
| Kafka image (KRaft) | `apache/kafka:3.8.1` |
| Debezium Connect image | `quay.io/debezium/connect:2.7.3.Final` |
| Confluent Avro converter (added to Connect) | `io.confluent:kafka-connect-avro-converter:7.7.1` and its dependencies |
| Schema Registry image | `confluentinc/cp-schema-registry:7.7.1` |
| Flink image | `flink:1.20.0-scala_2.12-java17` |
| Iceberg Flink runtime / AWS bundle / core | `org.apache.iceberg:*:1.7.1` (`iceberg-flink-runtime-1.20`, `iceberg-aws-bundle`, `iceberg-core`, `iceberg-data`, `iceberg-parquet`) |
| Hadoop client (Iceberg needs Hadoop classes; NFR Design review Minor) | `org.apache.hadoop:hadoop-client-api` and `hadoop-client-runtime` `3.3.6`, in Flink `lib/` |
| Flink Kafka connector | `org.apache.flink:flink-connector-kafka:3.3.0-1.20` |
| Flink Avro and registry format | `org.apache.flink:flink-avro-confluent-registry:1.20.0`, `flink-avro:1.20.0` |
| Flink S3 plugin | `flink-s3-fs-hadoop-1.20.0.jar` (shipped in the image's `opt/`) |
| Iceberg REST catalog image | `apache/iceberg-rest-fixture:1.7.1` |
| MinIO / client | `minio/minio:RELEASE.2024-10-13T13-34-11Z`, `minio/mc:RELEASE.2024-10-08T09-37-26Z` |
| Java libraries | `org.yaml:snakeyaml:2.3`, Jackson `2.17.2`, `org.postgresql:postgresql:42.7.4`, `info.picocli:picocli:4.7.6`, SLF4J `2.0.16`, Logback `1.5.8`, `net.logstash.logback:logstash-logback-encoder:8.0`, Confluent `kafka-avro-serializer:7.7.1` |
| Test libraries | JUnit `5.11.0`, AssertJ `3.26.3`, Mockito `5.13.0`, Testcontainers `1.20.2` (`postgresql` module) |
| Build plugins | JaCoCo `0.8.12`, `maven-checkstyle-plugin:3.5.0` with Checkstyle `10.18.2`, `com.spotify.fmt:fmt-maven-plugin:2.24` (google-java-format), `maven-surefire-plugin` / `maven-failsafe-plugin` `3.5.0`, `maven-shade-plugin:3.6.0`, `maven-enforcer-plugin:3.5.0` |
| Build container | `maven:3.9.9-eclipse-temurin-17` |

## Steps

### Part A — Project structure and test runner (US5.5)

- [x] **Step 1 — Maven skeleton** (US5.5, AC5.5.1, AC5.5.3; BR7.1, BR7.3; NFR7.1–7.3, NFR8.2)
  - Parent `pom.xml` with modules `cdc-common`, `cdc-control`, `cdc-job` and `cdc-buildcheck`
  - Every dependency and plugin version lives in `<dependencyManagement>` / `<pluginManagement>`, as exact versions only. `maven-enforcer-plugin` bans version ranges and SNAPSHOT dependencies
  - Release 17
  - `fmt-maven-plugin` runs `check` in `validate`
  - Checkstyle (`config/checkstyle.xml`, Google style, failing on warnings) runs in `validate`
  - Surefire runs `*Test`; Failsafe runs `*IT`
  - JaCoCo `prepare-agent`, then `report` and `check` in `verify` on a `report-aggregate` in `cdc-buildcheck`, with LINE COVEREDRATIO ≥ 0.80. Excludes: `**/*Main.class`, `**/CdcJob.class`, `**/cli/*Command.class` (wiring), `**/generated/**`
- [x] **Step 2 — Test runner bootstrap** (US5.5)
  - `scripts/mvn.sh`: runs the pinned Maven container on the repository. It uses `pwd -W` on Git Bash for Windows paths, mounts the Docker socket for Testcontainers, and sets `TESTCONTAINERS_HOST_OVERRIDE=host.docker.internal`
  - One placeholder-free smoke unit test, `cdc-common/src/test/java/dev/cdc/common/ExitCodeTest.java`, so the exact command in `unit-test-instructions.md` runs green before any feature code exists

### Part B — End-to-end check first (custom ordering)

- [x] **Step 3 — End-to-end check: `scripts/verify.sh`, the Construction Verification Command** (US5.1, AC5.1.1–AC5.1.4; US3.1–US3.3; team.md Walking Skeleton)
  - Steps, in order:
    1. Build the jars (`scripts/mvn.sh -B -DskipTests package`) and the images (`docker compose build`)
    2. Run `bin/cdc-control start`
    3. Expect exit 0, which includes the smoke check
    4. Run `bin/cdc-control smoke --phases insert,update,delete` as an explicit proof of insert, update and delete
    5. Check that no container has an out-of-memory flag or a restart count above 0 (NFR5.2)
    6. Print the volume sizes
    7. Print `VERIFY PASS` and exit 0, or `VERIFY FAIL: <reason>` and exit 1
    8. Leave the stack running unless `--down` is passed
  - The script and `bin/cdc-control` are written now and fail until Parts C–E exist. That is the end-to-end-first step of the Testing Contract
  - `.gitignore`: append `.env` and `target/`

### Part C — Stack (US5.1, US2.1; infrastructure-specification.md)

- [x] **Step 4 — `compose.yaml`** (AC5.1.1, AC5.1.4; NFR5.1, NFR6.1, NFR8.1)
  - Services: `postgres`, `kafka`, `connect`, `schema-registry`, `jobmanager`, `taskmanager`, `iceberg-rest`, `minio`, `minio-setup`, and `tools` (profile `tools`)
  - **Memory and ports:** `mem_limit` exactly per the infrastructure specification. Ports as in its network table, all `127.0.0.1:`-bound
  - **Health and order:** health checks as specified; start order through `depends_on` conditions
  - **Kafka listeners:** `INTERNAL://kafka:9092` and `HOST://localhost:29092`
  - **Single-broker settings:** replication factor 1 for the offsets topic, Connect's internal topics and `_schemas`
  - **Secrets:** environment only, from `.env`
  - **Volumes:** named volumes `pg-data`, `kafka-data`, `minio-data`
- [x] **Step 5 — Derived images** (`docker/`)
  - `docker/flink/Dockerfile`:
    - adds the Iceberg Flink runtime, the AWS bundle, Hadoop client jars, the Kafka connector and the Avro registry format to `lib/`
    - enables `flink-s3-fs-hadoop` under `plugins/s3-fs-hadoop/`
    - copies `docker/flink/log4j-console.properties`, which uses a JSON layout (NFR9.3), and `docker/flink/sql-client-init.sql`, which defines the `lake` catalog (BR5.2)
    - adds the shaded `cdc-job` jar under `/opt/cdc/`
  - `docker/connect/Dockerfile`: adds the Confluent Avro converter jars to the plugin path
  - `docker/tools/Dockerfile`: Temurin 17 JRE, the shaded `cdc-control` jar and a `cdc-control` launcher
  - All base images are pinned by tag
- [x] **Step 6 — PostgreSQL init and starter table** (C6, C2 schema, NFR6.3, NFR6.5; BR7.4; security-design.md, infrastructure Q1)
  - `docker/postgres/init/01-roles.sh` creates the logins from environment passwords:
    - `cdc_setup`: `CREATEDB`-free, owns the `cdc_control` schema
    - `cdc_capture`: `REPLICATION LOGIN`
    - `cdc_checker`: login only
    - the script also grants `cdc_setup` `CREATE` on schema `public`, which PostgreSQL 15 and later no longer grant by default
  - `docker/postgres/init/02-schema.sql`, run with `SET ROLE cdc_setup`:
    - schema `cdc_control` (C2, ADR-005; U2 adds the `registration` table)
    - table `cdc_control.debezium_signal(id varchar(42) PRIMARY KEY, type varchar(32) NOT NULL, data varchar(2048))`: the copy-request signal table (functional-design Q1, NFR Design Q1)
    - grants on it: `SELECT, INSERT, UPDATE` to `cdc_capture`. `cdc_capture` gets `SELECT` on `orders` when `cdc-control` adds it (Step 10)
    - table `public.orders` with exactly the C6 columns: `order_id bigint PRIMARY KEY`, `customer_id bigint NOT NULL`, `amount numeric(12,4) NOT NULL`, `status text NULL`, `is_paid boolean NOT NULL`, `order_date date NOT NULL`, `created_at timestamp NOT NULL`, `updated_at timestamptz NOT NULL`
    - 1,000 deterministic synthetic seed rows from `generate_series`, some with `status` NULL to exercise BR3.7
    - `ALTER TABLE public.orders REPLICA IDENTITY DEFAULT`
    - `CREATE PUBLICATION cdc_publication FOR TABLE cdc_control.debezium_signal`, owned by `cdc_setup`
    - `GRANT SELECT ON ALL TABLES IN SCHEMA public TO cdc_checker`
  - PostgreSQL settings in `compose.yaml`: `wal_level=logical`, `max_replication_slots=4`, `max_wal_senders=4`
- [x] **Step 7 — Settings files** (BR7.2, NFR6.2)
  - `.env.example` lists every setting with `change-me` for secrets:
    - `POSTGRES_PASSWORD`, `CDC_SETUP_PASSWORD`, `CDC_CAPTURE_PASSWORD`, `CDC_CHECKER_PASSWORD`
    - `MINIO_ROOT_USER`, `MINIO_ROOT_PASSWORD`
    - `CDC_COMMIT_INTERVAL=10s`, `CDC_JOB_PARALLELISM=2`, `CDC_TOPIC_RETENTION=7d`, `CDC_METADATA_FILE=/opt/cdc/config/tables.yaml`
  - `config/tables.yaml` holds the `orders` entry, as in C1's example. This settles C7's open question: the file path and service addresses are environment variables with documented defaults

### Part D — Shared code, then its unit tests

- [x] **Step 8 — `cdc-common` implementation**
  - `ExitCode` enum `0..4` (C7 shared constants)
  - `ReservedColumns` holds `_cdc_source_ts` and `_cdc_written_ts` (C5, BR4.4)
  - **`metadata` package** (BR1.1–BR1.3, BR1.5, BR1.6; AC1.1.1–AC1.1.4; NFR6.6):
    - records `MetadataFile`, `TableEntry`, `SourceRef`, `TargetRef`, `PartitionField`, `EntryRefusal`
    - `MetadataParser`, using SnakeYAML `SafeConstructor` with `LoaderOptions`: 1 MB code-point limit, `maxAliasesForCollections=50`, `nestingDepthLimit=20`
    - parsing returns a `ParseResult` with the valid entries and the refusals, or throws `InvalidMetadataFileException`, which maps to exit 3
  - `EntryChecks.partitionWithinKey(entry, pkColumns)` (BR1.4) and `EntryChecks.noReservedColumns(columns)` (BR4.4), shared by the control tool and the job
  - **`settings` package** (BR7.2, NFR6.4):
    - `Settings` reads the environment, then `.env`, then defaults
    - passwords have no default
    - `toString()` masks keys matching `*_PASSWORD` or `*_SECRET_KEY` as `***`
  - **`log` package** (NFR9.1, NFR9.3): `CdcLog.event(component, entry, table, outcome, reason)` writes through SLF4J with structured arguments. `logback.xml` uses the Logstash JSON encoder
- [x] **Step 9 — `cdc-common` unit tests**: `MetadataParserTest` (8), `EntryChecksTest` (6), `SettingsTest` (6), `CdcLogTest` (5). They cover the happy path, unknown keys, duplicates, a bad bucket count, the size, anchor and depth limits, a missing password, and masking.

### Part E — Control tool, then its unit and integration tests

- [x] **Step 10 — `cdc-control` implementation**
  - **`capture` package:**
    - `PublicationAdmin` (JDBC as `cdc_setup`), whose actions per new table are (BR2.2, NFR6.3, infrastructure Q1):
      - check the table's owner; if it is not `cdc_setup`, reject the entry with exit 2, naming the owner
      - `ALTER PUBLICATION cdc_publication ADD TABLE`
      - `GRANT SELECT ... TO cdc_capture`
      - insert an `execute-snapshot` signal row with `{"data-collections":["<schema>.<table>"],"type":"incremental"}`
    - identifiers are validated against `information_schema.tables` and quoted with `Driver`-safe quoting (NFR6.6)
    - `ConnectClient` (Connect REST):
      - creates the connector on first start, named `cdc-postgres`, with these settings:
        - `pgoutput`, `cdc_publication`, slot `cdc_slot`, `publication.autocreate.mode=disabled`, `topic.prefix=cdc`
        - `snapshot.mode=no_data`, `signal.data.collection=cdc_control.debezium_signal`
        - Avro converters pointing at the registry, `decimal.handling.mode=precise`, `time.precision.mode=adaptive_time_microseconds`
        - password `${env:CDC_CAPTURE_PASSWORD}` through `EnvVarConfigProvider`
      - reads and updates `table.include.list` (the captured table set, BR2.1, BR2.3)
    - `RegistryClient` (registry REST) reads the latest `cdc.{schema}.{table}-value` and `-key` schemas, waiting up to 120 s and polling every 2 s (BR2.4)
    - `CaptureController` runs WF3 and returns an `EntryOutcome` per entry: `READY`, `REFUSED`, `REJECTED` or `TIMED_OUT`, each with its reason. It applies `EntryChecks` against the registry key schema (BR1.4, BR4.4) and logs each outcome (NFR9.1)
  - **`flink` package:** `FlinkClient` (Flink REST) covers BR6.4 and NFR4.5:
    - `jobs/overview` for the job state
    - `stop` with a savepoint to `s3://cdc-state/savepoints`
    - finding the latest checkpoint or savepoint, through `jobs/<id>/checkpoints` or a listing of the `cdc-state` bucket
    - jar upload and `run` with `savepointPath`
  - **`health` package:** `HealthWaiter` polls each service's endpoint, up to 180 s in total, and names the unhealthy one, exit 4 (BR6.1)
  - **`smoke` package:** `SmokeCheck` (BR6.2, WF5; AC3.3.4, AC5.1.2):
    - inserts a marker row into `orders` as `cdc_setup`, with `order_id = 9_000_000_000_000 + epochMillis`
    - reads `demo.orders` through `IcebergReader` (the Iceberg REST catalog, `S3FileIO`, `IcebergGenerics`), polling every 2 s with a 120 s deadline per phase
    - optional `update` phase: sets `status='smoke-updated'` and waits for the new value
    - deletes the marker and waits for the key to be gone
    - names the failing phase, exit 1, and prints each phase's elapsed time (NFR1.2)
  - **`cli` package (wiring):** picocli `CdcControlMain` with commands:
    - `StartCommand` runs WF1 and BR6.3:
      - the smoke check runs only when the `orders` entry is `READY`
      - otherwise the command ends with exit 2 and names the entry; this fixes the open Minor point from the Functional Design review
    - `RestartCommand` runs WF2 and BR6.4
    - `SmokeCommand` takes `--phases`
    - each prints one line per entry and an overall line (NFR9.2)
  - `bin/cdc-control` (host launcher):
    - for `start`, it runs `docker compose up -d --wait`; if that fails, it names the unhealthy service and exits 4
    - it then runs `docker compose run --rm tools cdc-control "$@"`
- [x] **Step 11 — `cdc-control` unit tests**, each component's collaborators mocked:
  - `CaptureControllerTest` (8: new, already captured, rejected, timed out, refused partition, refused reserved name, ownership refusal, order kept)
  - `PublicationAdminTest` (5, SQL built with a mock connection)
  - `ConnectClientTest` (6, JDK `HttpServer` stub)
  - `RegistryClientTest` (5)
  - `FlinkClientTest` (6: running → stop with savepoint; stopped, failed or not started → latest state or fresh; stop fails → exit 4)
  - `HealthWaiterTest` (5)
  - `SmokeCheckTest` (6, with a fake source and reader)
  - `StartCommandOutcomeTest` (6: exit-code mapping, smoke skipped when `orders` is not ready)
- [ ] **Step 12 — `cdc-control` integration tests** (`*IT`):
  - `PublicationAdminIT` against `postgres:16.4` through Testcontainers, with the init scripts from Step 6: it adds a table, grants, writes a signal row, and refuses a foreign-owned table
  - `SmokeCheckSourceIT` (PostgreSQL insert, update and delete of the marker as `cdc_setup`)
  - `CaptureFlowIT`: `CaptureController` with PostgreSQL in a container and stubbed Connect and registry HTTP endpoints

### Part F — The Flink job, then its unit tests

- [ ] **Step 13 — `cdc-job` implementation** (US3.1–US3.3, US4.2, US2.1; BR3.1–BR3.8, BR4.1–BR4.3, BR5.1; NFR1.1, NFR3.1, NFR4.1, NFR4.3, NFR4.4)
  - `EntryPlanner`:
    - parses the metadata file
    - takes each entry's registry schemas and skips entries that fail `EntryChecks`, logging them
  - `LakehouseTables.ensure(entry, valueSchema, keySchema)` (BR5.1, BR1.6, C5):
    - maps Avro types to an Iceberg `Schema`, with the C4 mapping for the U1 type families, plus `_cdc_source_ts` and `_cdc_written_ts` as `timestamptz`
    - identifier fields are the key columns; partition specs come from C1
    - table properties: `format-version=2`, `write.upsert.enabled=true`, `cdc.contract_version=1`, `cdc.entry_name`
  - `ChangeRouter` (`MapFunction<GenericRecord, RowData>`, plus a tombstone filter):
    - turns the Debezium envelope into `RowData` with a `RowKind`: `c` and `r` → `INSERT`, `u` → `UPDATE_AFTER`, `d` → `DELETE` from `before` (BR3.1–BR3.5)
    - NULL stays NULL (BR3.7)
    - `_cdc_source_ts` comes from `source.ts_ms` (BR4.1); `_cdc_written_ts` from a clock at write (BR4.2)
  - `AvroToRowData` converts values for the `orders` types:
    - bigint, numeric, text, boolean, date, timestamp in microseconds
    - Debezium `ZonedTimestamp` strings become `timestamptz`
  - `CdcJob` (wiring, excluded from coverage):
    - `KafkaSource` per entry topic `cdc.<schema>.<table>`, with Confluent `KafkaAvroDeserializer` producing `GenericRecord`
    - `FlinkSink.forRowData(...).upsert(true).equalityFieldColumns(pk)`
    - checkpoints: every `CDC_COMMIT_INTERVAL` (10 s), `EXACTLY_ONCE`, the RocksDB state backend, storage `s3://cdc-state/checkpoints`, retained on cancellation, keeping the last 3
    - fixed-delay restart: 3 attempts, 10 s apart
    - parallelism from `CDC_JOB_PARALLELISM`
  - `cdc-job` is shaded, with Flink, Iceberg and Kafka connector jars as `provided` (they ship in the image)
- [ ] **Step 14 — `cdc-job` unit tests:**
  - `ChangeRouterTest` (8: create, read, update, delete, tombstone skipped, key change as delete and create, NULL kept, both timestamps set)
  - `AvroToRowDataTest` (7: each type family, `numeric(12,4)` exact, `ZonedTimestamp`)
  - `LakehouseTablesTest` (6, with an `InMemoryCatalog`: create with key and partition spec, reserved columns, existing table left alone, unpartitioned default)
  - `EntryPlannerTest` (5)

### Part G — Build checks, CI and docs

- [ ] **Step 15 — `cdc-buildcheck` module** (BR7.3, NFR6.1, NFR6.2, NFR5.1, NFR8.3). JUnit tests that read the repository files:
  - `PinCheckTest`: no `latest` or untagged image in `compose.yaml` or Dockerfiles, and no version range or missing version in the POMs
  - `PortCheckTest`: every published port starts with `127.0.0.1:`
  - `MemoryCheckTest`: every service has `mem_limit`, and the sum is 12 GB or less
  - `SecretScanTest`: no tracked file outside `.env.example` matches the credential patterns (`password\s*[:=]\s*\S{6,}` unless the value is `${...}` or `change-me`, `AKIA[0-9A-Z]{16}`, private-key headers)
  - The same module hosts the JaCoCo `report-aggregate` and `check`
- [ ] **Step 16 — GitHub Actions**: `.github/workflows/build.yml` runs on push and on pull requests to `master`. It uses `actions/checkout@v4` and `actions/setup-java@v4` (Temurin 17, Maven cache) and runs `mvn -B verify`. The ubuntu runner provides Docker for Testcontainers. No secrets are needed (NFR7.4).
- [ ] **Step 17 — Documentation**: `README.md` (none exists yet) covers:
  - prerequisites, then `cp .env.example .env`
  - `bin/cdc-control start` and `restart`, and `bash scripts/verify.sh`
  - the documented query (BR5.2, WF5b): `docker compose exec jobmanager ./bin/sql-client.sh -i /opt/cdc/sql-client-init.sql -e "SELECT * FROM lake.demo.orders"`, plus the message shown for an unknown table
  - exit codes and rollback
- [ ] **Step 18 — Run and record**:
  - run `scripts/mvn.sh -B verify` (with the full coverage floor) and `bash scripts/verify.sh`
  - fix failures without relaxing any gate
  - record the results in `code-summary.md`

## Story traceability

| Story | Steps |
|---|---|
| US5.5 build gate | 1, 2, 15, 16 |
| US5.1 start and smoke | 3, 4, 5, 10, 11, 18 |
| US1.1 register a table (restart) | 8, 10, 11, 12 |
| US2.1 copy existing rows | 6, 10, 12, 13 |
| US3.1 inserts | 13, 14, 3 |
| US3.2 updates | 13, 14, 3 |
| US3.3 deletes | 13, 14, 3, 10 |
| US4.2 query with change times | 13, 14, 5, 17 |

## Assumptions

- The Debezium PostgreSQL connector writes `timestamptz` as a `ZonedTimestamp` string rather than C4's `timestamp-micros`. The job converts it, in Step 13. Aligning the registry type with C4 exactly is U3's type-fidelity work.
- The capture user's `INSERT` and `UPDATE` on the signal table follow from the NFR design. If the pinned Debezium version needs no write access for incremental copies, the grant is dropped in Step 6.
- `apache/iceberg-rest-fixture` is a test-grade REST catalog. It is acceptable for a local demo, and its catalog state is kept in its container. On recreation the job re-creates tables from the topics (BR5.1, BR3.8).

## Sources

- `construction/u1-walking-skeleton/functional-design/` (functional-spec.md, rules.md, entities.md, traceability.json; review 2 Minor point)
- `construction/u1-walking-skeleton/nfr-requirements/`, `nfr-design/`, `infrastructure-design/`
- `inception/contract-design/contract-summary.md` (C1–C7), `inception/units-generation/unit-of-work.md` (U1), `inception/requirements-analysis/requirements.md`
- `aidlc/spaces/default/memory/team.md` (Testing Posture, Code Style, Way of Working), `project.md`

## Testing Contract

```json
{
  "version": 1,
  "methodology": "custom",
  "source": "team",
  "ordering": "For each piece of work we first write the end-to-end check that proves its behaviour, then implement the code, then write and run the unit tests for each layer before moving on.",
  "scope": "mvp",
  "test_strategy": "standard",
  "project_type": "greenfield",
  "applicable_notes": [
    {
      "layer": "org",
      "text": "We treat tests as a first-class deliverable in every Bolt. The specific\nmethodology (TDD, BDD, ATDD, or classic test-after) is affirmed at\npractices-discovery and recorded in `team.md` under this heading with explicit\n`Methodology` and `Ordering` fields; Code Generation resolves those fields\nindependently from coverage, tooling, and scope notes.\n\nWhen no posture has been affirmed, our default per scope is:\n- **Methodology**: test-after\n- **Ordering**: implement each applicable testable layer, then write and run\n  that layer's tests.\n- `mvp`, `enterprise`, `feature`, `infra` add an 80% line-coverage\n  floor and CI execution before merge.\n- `bugfix`, `security-patch` add a targeted regression for the specific\n  bug/vulnerability and require the existing suite to remain green.\n- `express` uses the Minimal strategy: requirement-driven unit tests (one per\n  requirement, with a happy-path floor per component); existing tests remain\n  green.\n- `poc`, `refactor`, `workshop`, `classic` add no extra new-test floor and require the\n  existing suite to remain green.\n\nThe active `Test Strategy` still applies in every scope and determines test\nvolume/types. Scope floors are additive; they never reduce or replace the\nselected strategy.\n\nBuild and Test verifies defined coverage floors and affirmed quality targets;\nthey may not be weakened to make a step pass.\n\nAffirm a stricter posture in `team.md` if the team commits to one."
    },
    {
      "layer": "team",
      "text": "Tests are part of every piece of work, not a later phase.\n\n- **Methodology**: custom\n- **Ordering**: For each piece of work we first write the end-to-end check that proves its behaviour, then implement the code, then write and run the unit tests for each layer before moving on.\n- **Methodology evidence**: affirmed in the practices interview as a mix:\n  end-to-end checks are written before the code, unit tests after it. Neither\n  pure TDD nor pure test-after describes that, so the methodology is `custom`.\n- **Coverage floor**: 80% line coverage, measured on all our Java code except\n  generated code and the job's start-up / wiring code.\n- **CI**: the Maven build and tests run in GitHub Actions and must pass before a\n  change lands on `master`.\n- **Build tool**: Maven; tests and coverage run as part of the Maven build.\n- **Test types**: end-to-end checks against the local stack (the\n  source-vs-lakehouse comparison check is one of them); unit tests for each\n  layer of our Java code; integration tests where a layer talks to PostgreSQL or\n  Kafka.\n- **Machine limit**: end-to-end checks must fit the 16 GB local machine with the\n  stack running; we keep them few and focused."
    }
  ],
  "obligations": {
    "strategy": "standard",
    "strategy_volume": [
      "Five to eight tests per component.",
      "Unit tests plus integration tests for key boundaries.",
      "Add E2E, performance, or security tests when requirements demand them."
    ],
    "scope_floor": [
      "Meet an 80% line-coverage floor.",
      "Run the selected tests in CI before merge."
    ],
    "combination_rule": "Apply every selected-strategy obligation and every scope-floor obligation; neither replaces the other, and a targeted scope regression may add the narrowest necessary test type beyond the strategy default."
  },
  "plan_profile": {
    "methodology": "custom",
    "runner_step": "Bootstrap the minimal test runner/configuration and record the exact unit-scoped command.",
    "runner_ready_before_first_test": true,
    "testable_layers": [
      "Data model / database behavior",
      "Repository / data access",
      "Business logic",
      "API / endpoint",
      "Frontend behavior"
    ],
    "steps": [
      "Project structure and production configuration skeleton.",
      "Bootstrap the minimal test runner/configuration and record the exact unit-scoped command.",
      "Custom ordering - For each piece of work we first write the end-to-end check that proves its behaviour, then implement the code, then write and run the unit tests for each layer before moving on.",
      "Implementation and tests - preserve that exact ordering; do not convert it to layer-local TDD.",
      "Environment/build configuration.",
      "Documentation and traceability."
    ]
  },
  "input_sha256": "sha256:6789496a23c45f3494ef4bb7a092fdfc65dd3d561a6c4d72ab43c67b5ab28301",
  "contract_sha256": "sha256:874b8051552da4ec8f43f665644ed2a6ea092388966ac637cdaee217b45def40"
}
```
