# Functional Specification — u1-walking-skeleton

The walking skeleton is the smallest version of the pipeline that runs end to end. It takes one table (`orders`) from PostgreSQL through change capture, Kafka (Avro with the schema registry), the Flink job and Iceberg, and it is started and checked with one command. It implements these stories from `stories.md`: US5.5, US5.1, US1.1, US2.1, US3.1, US3.2, US3.3 and US4.2.

This file is the source of truth for workflows and state machines. Data shapes are in `entities.md` and decision logic in `rules.md`. The diagram and the rules summary below are derived views.

## Scope

- **In:** one starter table with every supported type family; the start and restart commands; the smoke check; copying a new table on restart; inserts, updates and deletes; the two change-time columns; the build gate; settings from the environment.
- **Out (later units):**
  - refusal reasons beyond the minimal checks here, removal of entries, and registration records (U2)
  - exact type fidelity at edge values, multi-table isolation and schema changes (U3)
  - the load generator (U4)
  - the full comparison and freshness checks (U5)
  - kill-and-resume proofs, compaction and the README demo (U6)

## Workflows

### WF1 — Start (`cdc-control start`)

1. Read the settings (BR7.2). A missing password or invalid setting stops with exit code 3.
2. Read the metadata file (BR1.1) and validate each entry (BR1.2, BR1.3, BR1.5). Refused entries are logged by name with their reason.
3. Bring up the pinned stack: PostgreSQL, Kafka, the change-capture tool, the schema registry, Flink, and the lakehouse catalog and storage (BR7.3). Wait for each to report healthy. A component that does not come up is named and the command ends with exit code 4 (BR6.1).
4. Make sure the starter table exists with its synthetic seed rows (BR7.4).
5. Run the capture step, WF3.
6. Submit the job. At start it reads the metadata file and the registry schema of each entry, skips any entry that fails the same shared BR1.4 and BR4.4 checks (already refused and reported by WF3), and creates any missing lakehouse table (BR5.1). The job reports nothing back to the control tool: every refusal that sets the exit code is decided in WF3.
7. Run the smoke check, WF5.
8. Exit with the shared code (BR6.3).

### WF2 — Restart (`cdc-control restart`)

1. Read the settings and the metadata file, as in WF1 steps 1–2.
2. If the job is running, stop it with saved state. If that fails, change nothing and exit with code 4. If the job is not running (never started, stopped, or failed after BR6.5's attempts), take the latest saved state, or none when there is none (BR6.4).
3. Run the capture step, WF3.
4. Start the job from the saved state chosen in step 2, or fresh, with the current file, as in WF1 step 6. A fresh start re-reads the topics from the beginning, which is safe because writes are by key (BR3.8).
5. Exit with the shared code (BR6.3). No smoke check runs on restart.

### WF3 — Capture step (CaptureController)

1. Read the captured table set from the change-capture tool's configuration.
2. For each valid entry, decide whether it is new (BR2.1). Tables already captured are left alone (BR2.3).
3. For each new entry, in file order:
   1. add its source table to the capture publication and the capture table list;
   2. ask the capture tool to copy its existing rows while it keeps streaming (BR2.2);
   3. wait up to 2 minutes for the table's value schema to appear in the registry (BR2.4). If it does not appear, that entry is marked as timed out and does not start this time.

   If the capture tool rejects step 1 or 2, the entry is marked as rejected and does not start (BR2.2).
4. For every entry that is ready, whether new or already captured, read its registry schema and run the shared partition-within-key and reserved-name checks (BR1.4, BR4.4). An entry that fails is refused with its reason.
5. Report each entry's outcome to the calling command: ready, refused, rejected or timed out. Any refused, rejected or timed-out entry makes the command end with exit code 2 once the rest are running (BR6.3).

### WF4 — Applying changes (job: ChangeRouter, then LakehouseWriter)

For every event read from a captured table's topic:

1. If the value is empty (a tombstone), skip it (BR3.5).
2. Route the event to its entry's lakehouse table by topic.
3. By operation:
   - **create or read:** write the row by key (BR3.1);
   - **update:** write the row by key, with changes to one key applied in log order (BR3.2);
   - **delete:** remove the key (BR3.3).

   A key change arrives as a delete followed by a create (BR3.4). NULL values stay NULL (BR3.7).
4. Fill in `_cdc_source_ts` from the source change time (BR4.1) and `_cdc_written_ts` with the write time (BR4.2).
5. Commit every 10 seconds (BR4.3), which is when written rows become visible.

After a restart from saved state, changes since the last commit are read again. Writing by key makes this safe (BR3.8). If Kafka, the registry or the lakehouse fails, the job follows BR6.5.

### WF5 — Smoke check (ConsistencyChecker, minimal)

1. Insert one synthetic row with a unique marker key into the starter table (BR7.4).
2. Read the lakehouse table every few seconds until the marker key appears, for up to 2 minutes.
3. Delete the marker row from the source.
4. Read the lakehouse table until the marker key is gone, for up to 2 minutes. This proves a delete was applied (AC3.3.4).
5. Pass if both phases succeed. Otherwise fail, naming the phase that timed out, with exit code 1 (BR6.2).

### WF5b — Query a lakehouse table (US4.2)

1. The viewer runs the one query command documented in the README, naming a lakehouse table (BR5.2).
2. The command opens the stack's SQL client on the lakehouse catalog and lists the table's rows, with every source column plus `_cdc_source_ts` and `_cdc_written_ts`.
3. An unknown table is reported by name.

### WF6 — Build gate

1. Every build runs the formatter check, the static checker (including the pinned-version check), the tests and the coverage check (BR7.1, BR7.3).
2. GitHub Actions runs the same build, and a failure blocks landing on `master` (team.md, Way of Working).

## State machines

### Entry at start or restart

```mermaid
stateDiagram-v2
    [*] --> Read
    Read --> Refused: BR1.2 / BR1.3 / BR1.5 fails
    Read --> Valid
    Valid --> Captured: already in captured set (BR2.3)
    Valid --> New: not in captured set (BR2.1)
    New --> Rejected: capture tool rejects the request (BR2.2)
    New --> Copying: capture and copy requested (BR2.2)
    Copying --> TimedOut: no schema within 2 min (BR2.4)
    Copying --> Ready: schema in registry
    Captured --> Ready
    Ready --> Refused: BR1.4 / BR4.4 fails in the capture step
    Ready --> Streaming: job started, lakehouse table exists (BR5.1)
    Refused --> [*]
    Rejected --> [*]
    TimedOut --> [*]
    Streaming --> [*]: next restart
```

Text fallback, from → to (trigger):

- Read → Refused (an invalid entry)
- Read → Valid
- Valid → Captured (the table is already captured)
- Valid → New (the table is not yet captured)
- New → Rejected (the capture tool rejects the request)
- New → Copying (capture and copy are requested)
- Copying → TimedOut (no schema within 2 minutes)
- Copying → Ready (the schema appears)
- Captured → Ready
- Ready → Refused (partition column or reserved-name check fails in the capture step)
- Ready → Streaming (the job runs)

Refused, Rejected and TimedOut entries end the command with exit code 2. They are tried again at the next restart, because U1 keeps no state of its own (Q2).

### Job

```mermaid
stateDiagram-v2
    [*] --> NotStarted
    NotStarted --> Running: start or restart command (fresh)
    Running --> Restarting: infrastructure failure
    Restarting --> Running: restart succeeds (attempt 1-3, 10 s apart)
    Restarting --> Failed: 3 attempts used
    Running --> Stopped: stop with saved state (restart command)
    Stopped --> Running: restart command, from saved state
    Failed --> Running: restart command, from latest saved state
```

Text fallback:

- NotStarted → Running (the start or restart command, fresh)
- Running → Restarting (an infrastructure failure)
- Restarting → Running (up to 3 attempts, 10 seconds apart)
- Restarting → Failed (all 3 attempts used)
- Running → Stopped (the restart command)
- Stopped → Running (the restart command, from saved state)
- Failed → Running (the restart command, from the latest saved state)

## Entity relationships (derived from entities.md)

```mermaid
erDiagram
    MetadataFile ||--|{ TableEntry : contains
    TableEntry ||--o{ PartitionField : has
    TableEntry ||--|| LakehouseTableSpec : derives
    TableEntry ||--o| CaptureRequest : "new entry raises"
    CapturedTableSet ||--o{ TableEntry : "already captures"
    TableSchemaSnapshot ||--|| LakehouseTableSpec : shapes
    ChangeRecord }o--|| LakehouseTableSpec : "written to"
```

Text fallback: a MetadataFile contains entries, and each entry has zero or more partition fields and derives one lakehouse table. A new entry raises one capture request. The captured table set lists the entries already captured. Each lakehouse table is shaped by its table's registry schema, and change records are written to it.

## Rules summary (derived from rules.md)

| Group | Rules |
|---|---|
| Metadata file | BR1.1–BR1.6 |
| Capture and copy | BR2.1–BR2.4 |
| Applying changes | BR3.1–BR3.8 |
| Change times | BR4.1–BR4.4 |
| Lakehouse tables | BR5.1–BR5.2 |
| Commands | BR6.1–BR6.5 |
| Build and settings | BR7.1–BR7.4 |

## Integration points

| Contract | Role in U1 |
|---|---|
| C1 metadata file | Read by the control tool and the job. The example now partitions `orders` by `bucket` on `order_id` (BR1.4) |
| C3 change events | Produced by the capture tool, consumed by the job |
| C4 registry subjects | The job reads table shapes from the latest value schema |
| C5 lakehouse layout | Written by the job: source columns, key, partitioning and the two `_cdc_` columns |
| C6 starter table | `orders`, created and seeded with synthetic rows by the start command |
| C7 commands | `start` and `restart`, with exit codes 0–4, plus the documented lakehouse query (BR5.2) |

## Sources

- `inception/units-generation/unit-of-work.md` (U1) and `unit-of-work-story-map.md`
- `inception/user-stories/stories.md` (US5.5, US5.1, US1.1, US2.1, US3.1–US3.3, US4.2)
- `inception/requirements-analysis/requirements.md`
- `inception/domain-design/components.md`
- `inception/contract-design/contract-summary.md` (C1, C3–C7)
- `construction/u1-walking-skeleton/functional-design/functional-design-questions.md` [Q1] [Q2] [Q3] [Q4] [Q5]

## Assumptions & Open Questions

- [assumption] The capture tool's copy of a running table interleaves the copied rows with live changes so that the newest value wins. This is assumed from the tool's documented incremental snapshot behaviour and is checked in Code Generation against the pinned version.
- The C1 contract example now partitions by `bucket` on `order_id`, and C5 defines `_cdc_written_ts` as the job's write time; both were updated in `contract-summary.md` to match Q3 and Q4.
