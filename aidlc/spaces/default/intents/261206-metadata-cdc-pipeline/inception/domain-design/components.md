# Components — Metadata-Driven CDC Pipeline

The building blocks we write code for. Infrastructure (PostgreSQL, Kafka with the change-capture tool, Flink, Iceberg) is a dependency of these components, not a component (domain-design-questions.md). How they are grouped into deployable units is decided in Units Generation; data types and full schemas belong to Functional Design.

Decisions behind this catalogue are recorded in `decisions.md` (ADR-001 to ADR-006).

```yaml
components:
  - name: MetadataCatalog
    summary: Reads the YAML file of table entries and keeps the record of what is registered.
    behaviour: >
      Loads the metadata YAML file when the job or a command starts. Refuses an entry that is
      malformed (missing source or target), uses an unknown option name, or whose target is
      already used by another entry, naming the entry and the reason (US1.2). Compares the file
      with the last registered state: a new entry is "new", a missing entry is "removed"
      (replication stops, lakehouse data kept, US1.5), a removed entry that comes back is
      "re-registered" (lakehouse table emptied and copied again, US1.6), and a changed target or
      partitioning on a registered entry is refused with "remove and re-register instead"
      while the old settings stay in force (US1.6). A refused entry never stops valid ones.
    responsibilities:
      - Parse and structurally validate metadata entries
      - Keep the registration record of every entry (status, settings fingerprint, refusal reason)
      - Classify each entry as new, unchanged, removed, re-registered or refused-edit
      - Answer "which tables are registered, with which settings" for the other components
    depends_on: []
    dependents:
      - component: CaptureController
        interaction: gets the classified entries to validate against the source and to capture
      - component: ChangeRouter
        interaction: gets the registered entries to route change events to their tables
      - component: LakehouseWriter
        interaction: gets target, partitioning and re-registration status per table
      - component: ConsistencyChecker
        interaction: gets the registered source/target pairs to compare
    external_dependencies:
      - name: Metadata YAML file
        kind: other
        purpose: the entries an engineer edits (in the repository)
      - name: PostgreSQL (control schema)
        kind: database
        purpose: stores the registration records between restarts
    entities:
      - name: TableEntry
        identifier: entryName
        attributes: [entryName, sourceSchema, sourceTable, targetTable, partitioning, options]
      - name: RegistrationRecord
        identifier: entryName
        attributes: [entryName, status, settingsFingerprint, registeredAt, removedAt, refusalReason]
        references:
          - entity: TableEntry
            owned_by: MetadataCatalog
            relationship: each registration record tracks one table entry

  - name: CaptureController
    summary: Checks each registered source table and starts or stops its change capture.
    behaviour: >
      Runs on start and on the documented restart command, before any data moves. For each new
      or re-registered entry, checks in the source database that the table exists (US1.2), has
      a primary key (US1.3) and uses only supported column types (US1.4); a failure refuses that
      entry, records the reason in the catalog and logs the table and reason, while other
      entries proceed. For accepted entries it adds the table to the change-capture set and
      requests a copy of its existing rows, so changes follow with no gap or duplicate at the
      hand-over (US2.1). For removed entries it takes the table out of the capture set (US1.5).
    responsibilities:
      - Validate source tables against the source database before capture
      - Maintain the set of captured tables in the change-capture tool
      - Request the initial copy of existing rows for new and re-registered tables
      - Report validation outcomes back to the catalog
    depends_on:
      - component: MetadataCatalog
        interaction: reads classified entries and records validation outcomes
        style: sync
    dependents:
      - component: OperationsCommands
        interaction: start and restart commands run the controller before the job starts
    external_dependencies:
      - name: PostgreSQL (source)
        kind: database
        purpose: reads table definitions (keys, column types); hosts the capture signal for initial copies
      - name: Change-capture tool on Kafka
        kind: other
        purpose: streams row changes of captured tables into Kafka
    entities:
      - name: CaptureRequest
        identifier: requestId
        attributes: [requestId, entryName, kind, requestedAt, status]
        references:
          - entity: TableEntry
            owned_by: MetadataCatalog
            relationship: each capture request is for one table entry

  - name: ChangeRouter
    summary: In the Flink job, turns raw change events into per-table changes and guards against schema surprises.
    behaviour: >
      Reads change events from Kafka for every registered table in one job (US3.5) and keeps
      only registered tables. Normalises each event into an insert, update or delete with its
      key, values and source change time; a key change becomes a delete of the old key plus an
      insert of the new one (AC3.2.4); a rolled-back transaction never arrives (AC3.1.3). Orders
      changes per key so the last value wins (AC3.2.2). Compares each event's columns with the
      table's known columns: an added nullable column of a supported type passes on (US3.8);
      a dropped, renamed or retyped column stops that table only and is logged as needing
      manual handling (US3.7); a dropped source table stops that table only and is logged
      (US3.6). Other tables keep flowing in every case.
    responsibilities:
      - Route change events of registered tables to their target table
      - Normalise operations and carry the source change time
      - Detect column changes and dropped tables, and isolate the affected table
    depends_on:
      - component: MetadataCatalog
        interaction: knows which tables are registered and their targets
        style: sync
      - component: LakehouseWriter
        interaction: hands over normalised changes per table
        style: event
    dependents: []
    external_dependencies:
      - name: Kafka
        kind: queue
        purpose: source of change events
      - name: Flink
        kind: other
        purpose: runs the job, keeps saved state for restarts (US5.2)
    entities:
      - name: ChangeRecord
        identifier: changeId
        attributes: [changeId, targetTable, operation, keyValues, columnValues, sourceChangeTime, sourcePosition]
        references:
          - entity: TableEntry
            owned_by: MetadataCatalog
            relationship: each change belongs to one registered table entry
      - name: TableSchemaSnapshot
        identifier: targetTable
        attributes: [targetTable, columns, schemaStatus]

  - name: LakehouseWriter
    summary: In the Flink job, creates lakehouse tables and applies changes to them.
    behaviour: >
      Creates a lakehouse table on first registration with every source column, the source
      primary key as row key, the entry's partitioning, and two extra columns: source change
      time and lakehouse write time (US1.1, US4.2). Applies inserts, updates and deletes so each
      key holds its latest values or is absent (US3.1–US3.3). Keeps values exact: NULL stays
      NULL, timestamps keep microseconds, numeric keeps precision and scale (US3.4). On
      re-registration empties the table before the new copy lands (US1.6). Adds an added
      column on its own (US3.8). Writes commit so a restart from saved state loses or repeats
      nothing (US5.2).
    responsibilities:
      - Create lakehouse tables from entry settings
      - Apply inserts, updates and deletes per key
      - Stamp the two change-time columns
      - Empty a table on re-registration
    depends_on:
      - component: MetadataCatalog
        interaction: reads partitioning and re-registration status
        style: sync
    dependents:
      - component: ChangeRouter
        interaction: receives normalised changes per table
    external_dependencies:
      - name: Iceberg (with its catalog and file storage)
        kind: object-store
        purpose: holds the lakehouse tables
    entities:
      - name: LakehouseTableSpec
        identifier: targetTable
        attributes: [targetTable, columns, keyColumns, partitioning, changeTimeColumns]
        references:
          - entity: TableEntry
            owned_by: MetadataCatalog
            relationship: each lakehouse table is created from one table entry

  - name: LoadGenerator
    summary: Makes synthetic inserts, updates and deletes on the source tables at a chosen rate.
    behaviour: >
      Writes synthetic rows only (C-R1), covering every supported column type including NULLs,
      empty strings, microsecond timestamps and exact numerics (US4.1, US3.4). Runs a chosen
      mix of inserts, updates and deletes across 4–10 tables at a chosen total rate up to
      1,000 changes per second, within ±5% over a minute. Stops cleanly with no half-written
      transaction.
    responsibilities:
      - Generate synthetic values per supported type
      - Drive a mix of operations at a chosen rate
      - Create the demo source tables
    depends_on: []
    dependents: []
    external_dependencies:
      - name: PostgreSQL (source)
        kind: database
        purpose: target of generated changes
    entities:
      - name: GeneratorProfile
        identifier: profileName
        attributes: [profileName, tables, ratePerSecond, operationMix, duration]

  - name: ConsistencyChecker
    summary: Compares each source table with its lakehouse table, and helps measure freshness.
    behaviour: >
      Refuses to run while changes are in flight (US4.3). For each registered pair compares row
      counts, primary-key sets (listing keys on one side only) and a per-row checksum of the
      source columns, which excludes the two change-time columns and tells NULL from an empty
      string (US4.3, US4.4). Reports "match" or the differences per table and an overall pass /
      fail. Supplies the freshness helper: lists inserts and updates with their source change
      time and lakehouse write time, and applies the freshness rule to a sample of at least 20
      (US4.5, US4.6).
    responsibilities:
      - Detect that changes are in flight
      - Compare counts, keys and checksums per table
      - Produce the check report with overall pass / fail
      - Measure and judge freshness samples
    depends_on:
      - component: MetadataCatalog
        interaction: gets the registered source / target pairs
        style: sync
    dependents:
      - component: OperationsCommands
        interaction: the smoke check uses a single-key comparison
    external_dependencies:
      - name: PostgreSQL (source)
        kind: database
        purpose: reads source rows
      - name: Iceberg (via a query engine)
        kind: object-store
        purpose: reads lakehouse rows
      - name: Kafka
        kind: queue
        purpose: reads consumer lag to tell whether changes are in flight
    entities:
      - name: CheckReport
        identifier: runId
        attributes: [runId, startedAt, overallResult]
      - name: TableCheckResult
        identifier: resultId
        attributes: [resultId, runId, targetTable, sourceCount, lakehouseCount, sourceOnlyKeys, lakehouseOnlyKeys, mismatchedKeys]
        references:
          - entity: TableEntry
            owned_by: MetadataCatalog
            relationship: each result compares one registered table entry
      - name: FreshnessSample
        identifier: sampleId
        attributes: [sampleId, targetTable, keyValues, sourceChangeTime, lakehouseWriteTime, delay]

  - name: OperationsCommands
    summary: The documented commands that start, restart, smoke-check and compact the local stack.
    behaviour: >
      One command starts the local stack, runs the capture controller, submits the job and
      runs a smoke check that a row written to PostgreSQL appears in its lakehouse table,
      stopping with a message naming any component that fails (US5.1). The restart command
      stops the job keeping its saved state, runs the capture controller for any metadata
      change, and starts the job from that state; it is also how a new entry is picked up
      (ADR-001, US5.2). The compaction command compacts one named lakehouse table and refuses
      an unknown name (US5.6).
    responsibilities:
      - Start the stack and run the smoke check
      - Restart the job from saved state, applying metadata changes
      - Compact a lakehouse table on demand
    depends_on:
      - component: CaptureController
        interaction: runs validation and capture set-up before the job starts
        style: sync
      - component: ConsistencyChecker
        interaction: smoke check
        style: sync
    dependents: []
    external_dependencies:
      - name: Docker Compose
        kind: other
        purpose: runs the local stack with pinned versions and memory limits (US5.4)
      - name: Flink
        kind: other
        purpose: job submission, stop with saved state, start from saved state
      - name: Iceberg
        kind: object-store
        purpose: compaction
    entities: []
```

## Component Diagram

```mermaid
flowchart LR
  MetadataCatalog[MetadataCatalog]
  CaptureController[CaptureController]
  ChangeRouter[ChangeRouter]
  LakehouseWriter[LakehouseWriter]
  LoadGenerator[LoadGenerator]
  ConsistencyChecker[ConsistencyChecker]
  OperationsCommands[OperationsCommands]
  CaptureController -->|reads entries, records outcomes| MetadataCatalog
  ChangeRouter -->|registered tables| MetadataCatalog
  ChangeRouter -->|normalised changes| LakehouseWriter
  LakehouseWriter -->|partitioning, re-registration| MetadataCatalog
  ConsistencyChecker -->|source/target pairs| MetadataCatalog
  OperationsCommands -->|validate and capture| CaptureController
  OperationsCommands -->|smoke check| ConsistencyChecker
```

Text fallback: CaptureController, ChangeRouter, LakehouseWriter and ConsistencyChecker each read MetadataCatalog. ChangeRouter sends normalised changes to LakehouseWriter. OperationsCommands calls CaptureController (on start and restart) and ConsistencyChecker (for the smoke check). LoadGenerator stands alone and writes only to PostgreSQL. There are no cycles.

## Component Summary

| Component | Purpose | Depends On | Dependents | Entities Owned |
|---|---|---|---|---|
| MetadataCatalog | Read the YAML entries; keep the registration record | — | CaptureController, ChangeRouter, LakehouseWriter, ConsistencyChecker | TableEntry, RegistrationRecord |
| CaptureController | Validate source tables; start/stop capture; request initial copies | MetadataCatalog | OperationsCommands | CaptureRequest |
| ChangeRouter | Route and normalise change events; isolate schema surprises | MetadataCatalog, LakehouseWriter | — | ChangeRecord, TableSchemaSnapshot |
| LakehouseWriter | Create lakehouse tables; apply changes; stamp change times | MetadataCatalog | ChangeRouter | LakehouseTableSpec |
| LoadGenerator | Synthetic load at a chosen rate | — | — | GeneratorProfile |
| ConsistencyChecker | Counts, keys, checksums; freshness samples | MetadataCatalog | OperationsCommands | CheckReport, TableCheckResult, FreshnessSample |
| OperationsCommands | Start, restart, smoke check, compaction | CaptureController, ConsistencyChecker | — | — |

## Entity Ownership

| Entity | Owning Component | Identifier | Attributes | References |
|---|---|---|---|---|
| TableEntry | MetadataCatalog | entryName | entryName, sourceSchema, sourceTable, targetTable, partitioning, options | — |
| RegistrationRecord | MetadataCatalog | entryName | entryName, status, settingsFingerprint, registeredAt, removedAt, refusalReason | TableEntry |
| CaptureRequest | CaptureController | requestId | requestId, entryName, kind, requestedAt, status | TableEntry |
| ChangeRecord | ChangeRouter | changeId | changeId, targetTable, operation, keyValues, columnValues, sourceChangeTime, sourcePosition | TableEntry |
| TableSchemaSnapshot | ChangeRouter | targetTable | targetTable, columns, schemaStatus | — |
| LakehouseTableSpec | LakehouseWriter | targetTable | targetTable, columns, keyColumns, partitioning, changeTimeColumns | TableEntry |
| GeneratorProfile | LoadGenerator | profileName | profileName, tables, ratePerSecond, operationMix, duration | — |
| CheckReport | ConsistencyChecker | runId | runId, startedAt, overallResult | — |
| TableCheckResult | ConsistencyChecker | resultId | resultId, runId, targetTable, sourceCount, lakehouseCount, sourceOnlyKeys, lakehouseOnlyKeys, mismatchedKeys | TableEntry |
| FreshnessSample | ConsistencyChecker | sampleId | sampleId, targetTable, keyValues, sourceChangeTime, lakehouseWriteTime, delay | — |

## External Dependencies

| Component | Dependency | Kind | Purpose |
|---|---|---|---|
| MetadataCatalog | Metadata YAML file | other | Entries an engineer edits |
| MetadataCatalog | PostgreSQL (control schema) | database | Registration records between restarts |
| CaptureController | PostgreSQL (source) | database | Table definitions; capture signal for initial copies |
| CaptureController | Change-capture tool on Kafka | other | Streams row changes into Kafka |
| ChangeRouter | Kafka | queue | Change events |
| ChangeRouter | Flink | other | Runs the job; saved state |
| LakehouseWriter | Iceberg | object-store | Lakehouse tables |
| LoadGenerator | PostgreSQL (source) | database | Target of generated changes |
| ConsistencyChecker | PostgreSQL (source) | database | Source rows |
| ConsistencyChecker | Iceberg (via a query engine) | object-store | Lakehouse rows |
| ConsistencyChecker | Kafka | queue | Consumer lag (in-flight detection) |
| OperationsCommands | Docker Compose | other | Local stack, pinned versions, memory limits |
| OperationsCommands | Flink | other | Submit, stop with saved state, start from saved state |
| OperationsCommands | Iceberg | object-store | Compaction |

## Rationale

| Component | Why it is a separate building block |
|---|---|
| MetadataCatalog | Distinct data ownership: the only owner of what is registered. Every other component reads it, so its rules (refusals, re-registration) live in one place (ADR-001, ADR-005). |
| CaptureController | Distinct lifecycle: runs before the job, at start and restart, against the source database; refusals happen before any data moves (ADR-002). |
| ChangeRouter | Distinct concern: event semantics and schema guarding change for different reasons than lakehouse writing (ADR-003). |
| LakehouseWriter | Distinct concern and dependency: everything that touches Iceberg table layout and commits (ADR-003, ADR-006). |
| LoadGenerator | Distinct user and change rate: a test-load tool that knows nothing about the pipeline (ADR-004). |
| ConsistencyChecker | Distinct user (the demo viewer) and the oracle for most end-to-end checks; must stay independent of the pipeline code it checks (ADR-004). |
| OperationsCommands | Distinct user (the operator) and lifecycle: orchestrates the stack, not data (ADR-004). |

**Alternatives Rejected** (details in `decisions.md`):

- Metadata as a streamed PostgreSQL table or a Kafka topic (ADR-001). Rejected in favour of a YAML file read at start-up with a manual restart command.
- Capturing every source table and filtering in the job (ADR-002). Rejected because tables registered later would not get their existing rows copied, and unregistered data would flow through Kafka.
- One replication-job component (ADR-003). Rejected because routing and writing are tested and changed separately.
- One toolkit, or one component per tool (ADR-004). Rejected because they mix users or split too finely.

## Sources

- [desc] Initial description: the Flink job must be metadata-driven, so every new table is a metadata entry, not a job.
- [scope] Workflow-selected scope: `mvp`.
- `inception/requirements-analysis/requirements.md` (FR1–FR9, NFR1–NFR9)
- `inception/user-stories/stories.md` (US1.1–US5.7)
- `inception/practices-discovery/team-practices.md`
- `inception/domain-design/domain-design-questions.md` [Q1] [Q2] [Q3] [Q4] [Q5]

## Assumptions & Open Questions

- [assumption] Registration records are kept in a small control schema in the local PostgreSQL (ADR-005); nothing in the answers fixed where.
- [assumption] The lakehouse is queried through a query engine for the checker and the demo; which one is a later tech-stack decision.
- Open: US1.7 and US1.8 are no longer delivered (ADR-001). The team's Walking Skeleton practice still says the onboarding experiment runs first. That line no longer applies to this work and can be updated in the team's practices.
