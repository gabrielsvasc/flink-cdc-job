# Contract Summary

The formal agreements at every boundary of the pipeline. All six units live in one repository, so the boundaries are shared files, shared data and command-line interfaces, not network APIs. Sources: `unit-of-work.md`, `unit-of-work-dependency.md`, `components.md`, `requirements.md`, `contract-design-questions.md` (Q1–Q5, confirmed summary).

## Contracts

| # | Provider Unit | Consumer | Mechanism | Owner |
|---|---|---|---|---|
| C1 | U1 u1-walking-skeleton (MetadataCatalog) | External: data engineer (writes it); U1/U2 job and control tool; U5 checker (read it) | Shared file schema (YAML) | U1 |
| C2 | U2 u2-registration-rules (MetadataCatalog) | U1/U2 control tool; U2/U3 job (LakehouseWriter) | Shared database schema (PostgreSQL control schema) | U2 |
| C3 | U1 u1-walking-skeleton (CaptureController configures the change-capture tool) | U1/U3 job (ChangeRouter) | Async events: Kafka, Avro, one topic per table | U1 |
| C4 | U1 u1-walking-skeleton (capture configuration) | U1/U3 job (ChangeRouter) | Schema registry subjects (Confluent Schema Registry) | U1 |
| C5 | U1 u1-walking-skeleton, extended by U3 (LakehouseWriter) | U5 checker; U6 freshness procedure; External: demo viewer queries | Shared table schema (Iceberg) | U1 (U3 extends additively) |
| C6 | U4 u4-load-generator | U1–U3 pipeline (captured); U5 checker (compares) | Shared database schema (PostgreSQL source tables) | U4 (U1 ships one starter table) |
| C7 | U1, U5, U6 (control tool, checker tool, generator tool) | External: operator and viewer; end-to-end checks | Command-line interface with exit codes and a JSON report | Each tool's unit; shared conventions owned by U1 |

## Contract ownership rules

- **Owner:** the owning unit writes and changes the spec. Other units consume it as written.
- **Versioning (Q2):** every contract carries a version number: `version` in C1, `contract_version` in C2's records and in C7's JSON reports, and the Avro schema version in C3/C4. All start at 1.
- **Additive changes are safe:** readers ignore unknown fields and columns. New optional fields have defaults.
- **Breaking changes** (removing or renaming a field, changing a type or meaning) raise the version and update every consumer in the same commit. This is possible because everything lives in one repository, and the build runs every unit's tests.
- **Shared constants:** the change-time column names (C5) and the exit codes (C7) live in the common module and are imported by every consumer, never retyped. This addresses the domain-design review point on who owns those names.

---

## C1 — Metadata file

```yaml
# shared-schema: metadata file (contract version 1)
# Location: config/tables.yaml in the repository (path passed to every tool and the job)
type: object
required: [version, tables]
additionalProperties: false
properties:
  version:
    type: integer
    const: 1
  tables:
    type: array
    items:
      type: object
      required: [name, source, target]
      additionalProperties: false        # an unknown key is a refusal (US1.1 AC1.1.4)
      properties:
        name:
          type: string
          pattern: "^[a-z][a-z0-9_]{0,62}$"   # entryName; unique in the file
        source:
          type: object
          required: [schema, table]
          properties:
            schema: { type: string }
            table:  { type: string }
        target:
          type: object
          required: [namespace, table]
          properties:
            namespace: { type: string }   # Iceberg namespace
            table:     { type: string }   # unique across entries (US1.2 AC1.2.3)
        options:
          type: object
          additionalProperties: false
          properties:
            partitioning:
              type: array                 # empty or absent = unpartitioned (AC1.1.3)
              items:
                type: object
                required: [column, transform]
                properties:
                  column:    { type: string }
                  transform: { enum: [identity, day, month, year, bucket] }
                  buckets:   { type: integer, minimum: 2 }   # required when transform = bucket
```

Example:

```yaml
version: 1
tables:
  - name: orders
    source: { schema: public, table: orders }
    target: { namespace: demo, table: orders }
    options:
      partitioning:
        - { column: order_id, transform: bucket, buckets: 8 }
```

**Failure behaviour:**

- The file cannot be parsed, or `version` is unknown: the tool or job stops with exit code 3 (C7) before anything moves.
- One entry is invalid: only that entry is refused (logged with its name and reason, US1.2). The other entries proceed.
- A duplicate `name` or a duplicate `target`: both entries are refused and named.

---

## C2 — Registration records

```yaml
# shared-schema: PostgreSQL control schema (contract version 1)
schema: cdc_control            # never captured; separate database user (ADR-005)
tables:
  registration:
    primary_key: [entry_name]
    columns:
      entry_name:          { type: text, not_null: true }
      status:              { type: text, not_null: true,
                             enum: [pending_copy, registered, removed, refused] }
      settings_fingerprint: { type: text, not_null: true }   # hash of source, target, partitioning
      source_schema:       { type: text, not_null: true }
      source_table:        { type: text, not_null: true }
      target_namespace:    { type: text, not_null: true }
      target_table:        { type: text, not_null: true }
      refusal_reason:      { type: text, nullable: true }
      registered_at:       { type: timestamptz, nullable: true }
      removed_at:          { type: timestamptz, nullable: true }
      updated_at:          { type: timestamptz, not_null: true }
      contract_version:    { type: integer, not_null: true, default: 1 }
```

**Status meanings:**

- `pending_copy`: accepted and waiting for, or in, its initial copy (new or re-registered).
- `registered`: the copy has finished and the table is streaming.
- `removed`: the entry was deleted from the file. Its lakehouse data is kept.
- `refused`: the entry is invalid or its source table is unsuitable (`refusal_reason` says why).

Who sets each transition, the re-registration emptying, and crash recovery are designed in U2's Functional Design (domain-design review R-03).

**Failure behaviour:** the control schema cannot be reached. The control tool stops with exit code 4 (C7). The job does not start.

---

## C3 — Change events on Kafka

```yaml
# AsyncAPI-style description (contract version 1)
asyncapi: 2.6.0
info:
  title: Source change events
  version: "1"
channels:
  cdc.{schema}.{table}:          # one topic per captured source table
    parameters:
      schema: { description: source schema name }
      table:  { description: source table name }
    subscribe:
      message:
        contentType: application/vnd.apache.avro+binary
        headers:
          description: none required
        payload:
          # Envelope produced by the change-capture tool; value schema registered under C4
          type: object
          properties:
            before:  { description: row values before the change; null for insert and snapshot reads }
            after:   { description: row values after the change; null for delete }
            op:      { enum: [c, u, d, r], description: "create, update, delete, read (initial copy)" }
            ts_ms:   { type: integer, description: time the capture tool processed the change }
            source:
              type: object
              properties:
                ts_ms: { type: integer, description: commit time in the source database; used as the source change time }
                lsn:   { type: integer, description: source log position; orders changes }
                schema: { type: string }
                table:  { type: string }
        bindings:
          kafka:
            key: { description: Avro record of the primary-key columns (subject C4 "-key") }
```

**Rules:**

- Changes to one key arrive in commit order. The record key is the primary key, so all changes to one key land in one partition.
- An update that changes the primary key arrives as a delete of the old key and an insert of the new key (AC3.2.4).
- Initial-copy rows arrive with `op: r`, before the table's later changes.
- Deletes may be followed by a tombstone (null value). The router ignores tombstones.

**Failure behaviour:** Kafka or the registry is unreachable. The job fails and restarts from saved state with up to 3 attempts, 10 seconds apart, then stops with a logged error. No event is skipped (Q4).

---

## C4 — Schema registry subjects

```yaml
# shared-schema: Confluent Schema Registry subjects (contract version 1)
registry: Confluent Schema Registry (version pinned in the stack definition)
subjects:
  "cdc.{schema}.{table}-key":   { format: AVRO, content: primary-key columns }
  "cdc.{schema}.{table}-value": { format: AVRO, content: change envelope with row record (C3) }
compatibility: BACKWARD           # adding an optional column is accepted; dropping or retyping is not
type_mapping:                     # source type -> Avro (logical) type, per FR2.5
  smallint|integer|bigint: int / long
  numeric(p,s):            bytes with logical type decimal(p, s)   # exact (AC3.4.4)
  text|varchar:            string
  boolean:                 boolean
  date:                    int with logical type date
  timestamp:               long with logical type local-timestamp-micros   # microseconds (AC3.4.3)
  timestamptz:             long with logical type timestamp-micros (UTC)
  nullable column:         union [null, T]   # NULL distinct from "" (AC3.4.2)
```

**Rules:**

- The job reads a table's columns and types from its latest value schema. This is how the schema reaches the job (domain-design review R-02, settled by Q1).
- A schema change that the registry rejects, or that the router judges non-additive, stops that table only (US3.7).

**Licence note:** Confluent Schema Registry is free to use under the Confluent Community License, which is source-available rather than open source. It is recorded as an accepted exception to the team's "free and open-source tools only" rule. Cost stays zero (Q5).

---

## C5 — Lakehouse table layout

```yaml
# shared-schema: Iceberg table per entry (contract version 1)
identifier: "{target.namespace}.{target.table}"
columns:
  - every source column, same name, type per C4 mapping, same nullability
  - _cdc_source_ts:  { type: timestamptz (microseconds), not_null: true,
                       meaning: commit time of the change in the source (C3 source.ts_ms) }
  - _cdc_written_ts: { type: timestamptz (microseconds), not_null: true,
                       meaning: time the job wrote the change; it becomes visible at the next commit, at most one commit interval (10 s) later }
identifier_fields: source primary-key columns
partitioning: from C1 options.partitioning; none when absent
row_semantics: one row per key holding its latest values; deleted keys absent
table_properties:
  cdc.contract_version: "1"
  cdc.entry_name: "{entry name}"
```

**Rules:**

- The two `_cdc_` columns are reserved names, kept as constants in the common module. They are excluded from the checker's checksum (US4.4 AC4.4.4). A source column with either name is refused at registration.
- Data becomes visible in commits, every 10 seconds. `_cdc_written_ts` is the time the job wrote the change, so freshness is `_cdc_written_ts − _cdc_source_ts` plus the commit interval (US4.5; settled in u1-walking-skeleton Functional Design Q4).
- Partition columns must be primary-key columns; an entry partitioned on any other column is refused (u1-walking-skeleton Functional Design Q3).

**Failure behaviour:** a write or commit fails. The job fails and restarts from saved state (Q4). A half-written commit is never visible.

---

## C6 — Demo source tables

```yaml
# shared-schema: PostgreSQL source tables created by the generator (contract version 1)
schema: public
rules:
  - every table has a primary key
  - columns use only FR2.5 types
  - all values are synthetic (C-R1)
  - the replication settings needed by the change-capture tool are applied by the generator's setup
starter_table:                  # shipped by U1 for the walking skeleton
  orders:
    columns:
      order_id:    { type: bigint, primary_key: true }
      customer_id: { type: bigint, not_null: true }
      amount:      { type: "numeric(12,4)", not_null: true }
      status:      { type: text, nullable: true }
      is_paid:     { type: boolean, not_null: true }
      order_date:  { type: date, not_null: true }
      created_at:  { type: timestamp, not_null: true }
      updated_at:  { type: timestamptz, not_null: true }
generator_tables: 4 to 10 tables in the same shape family; defined in U4's Functional Design
```

**Failure behaviour:** the generator cannot connect. It stops with exit code 4 (C7). A transaction in progress is rolled back, so nothing is half-written (AC4.1.3).

---

## C7 — Command-line tools

```yaml
# CLI contract (contract version 1)
tools:
  cdc-control:                 # control tool (U1, extended by U2 and U6)
    commands:
      start:    { does: "start stack, run capture controller, submit job, smoke check", unit: U1 }
      restart:  { does: "stop job with saved state, run capture controller, start from saved state", unit: U1 }
      compact:  { args: ["<namespace.table>"], does: "compact one lakehouse table", unit: U6 }
  cdc-generate:                # generator tool (U4)
    options: [--tables, --rate, --mix, --duration]
  cdc-check:                   # checker tool (U5)
    commands:
      compare:   { does: "counts, keys, checksums for every registered table" }
      freshness: { options: [--sample-size], does: "measure and judge a freshness sample" }
    options: [--report <path>]
exit_codes:                    # shared constants in the common module
  0: success / check passed
  1: check ran and failed (differences or freshness rule not met)
  2: refused (an input was rejected: unknown table, changes in flight, invalid entry)
  3: invalid configuration (metadata file unreadable or wrong version)
  4: infrastructure error (a component could not be reached)
output:
  stdout: one-line summary per table, then an overall line
  report: JSON written to --report path (checker and freshness)
```

Check report (JSON):

```yaml
# shared-schema: check report (contract version 1)
type: object
required: [contract_version, run_id, started_at, kind, overall, tables]
properties:
  contract_version: { const: 1 }
  run_id:     { type: string }
  started_at: { type: string, format: date-time }
  kind:       { enum: [compare, freshness] }
  overall:    { enum: [pass, fail, refused] }
  refusal_reason: { type: [string, "null"] }
  tables:
    type: array
    items:
      type: object
      required: [table, result]
      properties:
        table:  { type: string }
        result: { enum: [match, differ] }
        source_count:      { type: integer }
        lakehouse_count:   { type: integer }
        source_only_keys:  { type: array, maxItems: 100 }   # first 100 listed; counts always given
        lakehouse_only_keys: { type: array, maxItems: 100 }
        mismatched_keys:   { type: array, maxItems: 100 }
        freshness:
          type: object
          properties:
            sample_size: { type: integer }
            within_60s_pct: { type: number }
            max_delay_s:    { type: number }
            rule_met:       { type: boolean }
```

---

## Open questions

| Contract | Question | Blocks |
|---|---|---|
| C2 | Who sets each status transition; order and crash recovery of emptying versus copying on re-registration | U2 |
| C3 | How the checker detects "changes in flight": consumer lag at zero for every topic, or also the generator stopped? | U5 |
| C6 | The exact 4–10 generator tables and their sizes | U4 |
| C7 | Where Docker Compose service names and the metadata file path are passed (environment variables or flags) | U1 |

## Sources

- `inception/units-generation/unit-of-work.md`, `unit-of-work-dependency.md`
- `inception/domain-design/components.md`, `decisions.md` (ADR-001, ADR-005, ADR-006)
- `inception/requirements-analysis/requirements.md` (FR1.1, FR1.3, FR2.5, FR7, NFR6, NFR8)
- `inception/user-stories/stories.md` (acceptance criteria cited inline)
- `inception/contract-design/contract-design-questions.md` [Q1] [Q2] [Q3] [Q4] [Q5]

## Assumptions & Open Questions

- [assumption] Topic and subject names follow the pattern `cdc.{schema}.{table}`. The exact prefix is a configuration detail.
- [assumption] Partition transforms are limited to identity, day, month, year and bucket for the first version.
- [assumption] Exit codes 0–4 are enough for the end-to-end checks.
- The open contract points are listed in the table above.
