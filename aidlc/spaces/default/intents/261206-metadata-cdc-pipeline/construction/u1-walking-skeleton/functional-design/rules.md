# Business Rules — u1-walking-skeleton

```yaml
rules:
  # BR1 — Metadata file (MetadataCatalog, contract C1)
  - id: BR1.1
    statement: The metadata file must parse and carry version 1.
    category: validation
    applies_to: MetadataFile
    trigger: job start, start command, restart command
    logic: IF the file is missing, cannot be parsed, or its version is not 1 THEN nothing starts
    violation: the command stops with exit code 3 and names the file and the problem; the job does not start
    source: FR1.1
  - id: BR1.2
    statement: Unknown keys are refused.
    category: validation
    applies_to: MetadataFile, TableEntry, PartitionField
    trigger: reading the file
    logic: IF an entry (or anything inside it) has a key not in the contract THEN that entry is refused; IF the top level has an unknown key THEN the file is invalid (BR1.1)
    violation: the entry is refused with its name and the unknown key; the other entries proceed
    source: FR1.1
  - id: BR1.3
    statement: Entry names and target tables are unique.
    category: validation
    applies_to: TableEntry
    trigger: reading the file
    logic: IF two entries share a name or a target namespace and table THEN both are refused
    violation: both entries are refused and named; the others proceed
    source: FR1.1
  - id: BR1.4
    statement: Partition columns must be primary-key columns.
    category: constraint
    applies_to: PartitionField
    trigger: the control tool's capture step (WF3), once the source primary key is known from the registry schema; the job applies the same shared check at start and skips a refused entry
    logic: IF a partition column is not part of the source primary key THEN the entry is refused
    violation: the control tool refuses the entry with the column named and ends with exit code 2; the others proceed
    source: FR1.2
  - id: BR1.5
    statement: A bucket partition needs a bucket count of at least 2; other transforms take none.
    category: validation
    applies_to: PartitionField
    trigger: reading the file
    logic: IF transform is bucket AND buckets is missing or below 2, OR transform is not bucket AND buckets is set THEN the entry is refused
    violation: the entry is refused with the reason
    source: FR1.2
  - id: BR1.6
    statement: An entry with no options gives a full, unpartitioned copy keyed by the source key.
    category: policy
    applies_to: TableEntry, LakehouseTableSpec
    trigger: creating the lakehouse table
    logic: IF partitioning is absent or empty THEN the lakehouse table is unpartitioned, has every source column, and its row key is the source primary key
    violation: n/a
    source: FR1.2

  # BR2 — Capture and copy (CaptureController)
  - id: BR2.1
    statement: A new entry is a valid entry whose source table is not yet captured.
    category: policy
    applies_to: TableEntry, CapturedTableSet
    trigger: start and restart commands
    logic: IF an entry is valid AND its source table is not in the captured table set THEN it is new
    violation: n/a
    source: FR1.1
  - id: BR2.2
    statement: A new table is captured and copied without stopping the others.
    category: policy
    applies_to: CaptureRequest
    trigger: a new entry found by BR2.1
    logic: add the table to the capture publication and table list, then ask the capture tool to copy its existing rows while it keeps streaming; the copy interleaves with live changes so no change is lost or applied twice
    violation: if the capture tool rejects the request, the entry is not started, the reason is logged and the command ends with exit code 2
    source: FR2.1
  - id: BR2.3
    statement: Tables already captured are not touched.
    category: constraint
    applies_to: CapturedTableSet
    trigger: start and restart commands
    logic: IF a source table is already captured THEN no copy is requested and its capture is not interrupted
    violation: n/a
    source: FR1.1
  - id: BR2.4
    statement: A new table starts only once its schema is in the registry.
    category: constraint
    applies_to: CaptureRequest, TableSchemaSnapshot
    trigger: restart, after BR2.2
    logic: wait up to 2 minutes for the table's value schema; IF it does not appear THEN the entry is not started this time
    violation: the entry is named as timed out, the job starts with the other entries, exit code 2
    source: FR2.1

  # BR3 — Applying changes (ChangeRouter, LakehouseWriter)
  - id: BR3.1
    statement: Inserted and copied rows are written by key.
    category: policy
    applies_to: ChangeRecord
    trigger: operation create or read
    logic: write the after values under the row's key; IF the key already exists THEN replace it
    violation: n/a
    source: FR2.1, FR2.2
  - id: BR3.2
    statement: Updates keep the latest value per key.
    category: policy
    applies_to: ChangeRecord
    trigger: operation update
    logic: changes to one key are applied in source log order, and the last one wins
    violation: n/a
    source: FR2.3
  - id: BR3.3
    statement: A delete removes the key.
    category: policy
    applies_to: ChangeRecord
    trigger: operation delete
    logic: remove the row with the key from before; a later insert with the same key brings it back once
    violation: n/a
    source: FR2.4
  - id: BR3.4
    statement: A key change is a delete of the old key and an insert of the new one.
    category: policy
    applies_to: ChangeRecord
    trigger: an update that changes the primary key, which arrives as delete plus create
    logic: apply BR3.3 to the old key, then BR3.1 to the new key
    violation: n/a
    source: FR2.3
  - id: BR3.5
    statement: Tombstones are ignored.
    category: validation
    applies_to: ChangeRecord
    trigger: an event with an empty value
    logic: IF the value is empty THEN skip it
    violation: n/a
    source: FR2.4
  - id: BR3.6
    statement: Only committed source changes appear.
    category: constraint
    applies_to: ChangeRecord
    trigger: always
    logic: only changes from committed transactions are captured, so a rolled-back row never reaches the lakehouse
    violation: n/a
    source: FR2.2
  - id: BR3.7
    statement: NULL stays NULL.
    category: constraint
    applies_to: ChangeRecord, LakehouseTableSpec
    trigger: any write
    logic: a NULL source value is written as NULL, never as an empty or default value
    violation: n/a
    source: FR2.3, FR2.5
  - id: BR3.8
    statement: Replays after a restart do not duplicate rows.
    category: constraint
    applies_to: ChangeRecord
    trigger: the job resumes from saved state and re-reads changes
    logic: because every write is by key (BR3.1–BR3.3), re-applying a change already applied leaves the same result
    violation: n/a
    source: FR2.1, NFR4

  # BR4 — Change times (LakehouseWriter, contract C5)
  - id: BR4.1
    statement: _cdc_source_ts holds the source change time.
    category: calculation
    applies_to: LakehouseTableSpec
    trigger: any write
    logic: copy the change's source commit time; for copied rows (operation read) it is the time the row was read
    violation: n/a
    source: FR6.1
  - id: BR4.2
    statement: _cdc_written_ts holds the time the job wrote the row.
    category: calculation
    applies_to: LakehouseTableSpec
    trigger: any write
    logic: stamp the job's write time; the row becomes visible at the next commit, at most one commit interval later (contract C5 as amended)
    violation: n/a
    source: FR6.1
  - id: BR4.3
    statement: Commits happen every 10 seconds.
    category: policy
    applies_to: LakehouseTableSpec
    trigger: always
    logic: written rows become visible at most 10 seconds after _cdc_written_ts; freshness measurement (U5) adds this interval
    violation: n/a
    source: NFR1
  - id: BR4.4
    statement: The change-time columns are reserved and excluded from checksums.
    category: constraint
    applies_to: LakehouseTableSpec
    trigger: the control tool's capture step (WF3) for each entry; the job applies the same shared check at start; any checksum
    logic: the two names are shared constants; IF a source table has a column with either name THEN the entry is refused; checksums leave both columns out
    violation: the control tool refuses the entry with the column named and ends with exit code 2; the job skips it
    source: FR6.1, FR7.3

  # BR5 — Lakehouse tables (LakehouseWriter)
  - id: BR5.1
    statement: A missing lakehouse table is created at job start from the registry schema.
    category: policy
    applies_to: LakehouseTableSpec
    trigger: job start, for each valid entry
    logic: IF the target table does not exist THEN create it with every source column (types per C4), the two change-time columns, row key = source primary key, and the entry's partitioning; an empty source table gives an empty lakehouse table
    violation: a creation failure is an infrastructure failure (BR6.5)
    source: FR1.2, FR6.1
  - id: BR5.2
    statement: Any lakehouse table can be queried with one documented command.
    category: policy
    applies_to: LakehouseTableSpec
    trigger: the viewer wants to inspect a table
    logic: the README documents one command that opens the stack's SQL client on the lakehouse catalog and lists a table's rows with every source column and the two change-time columns
    violation: if the table does not exist, the query says so by name
    source: FR6.1

  # BR6 — Commands (OperationsCommands, ConsistencyChecker smoke)
  - id: BR6.1
    statement: Start brings up every component and names the one that fails.
    category: policy
    applies_to: OperationsCommands
    trigger: start command
    logic: start the stack, wait for each component to report healthy within its timeout, then submit the job
    violation: the command stops, names the component that did not come up, exit code 4
    source: FR9.1
  - id: BR6.2
    statement: The smoke check proves an insert and a delete reach the lakehouse.
    category: validation
    applies_to: SmokeCheckResult
    trigger: start command, after the job is submitted
    logic: insert a synthetic marked row in the starter table, wait up to 2 minutes for its key in the lakehouse, delete it, wait up to 2 minutes for the key to be gone
    violation: result fail, the phase that timed out is named, exit code 1
    source: FR9.1, FR7.1
  - id: BR6.3
    statement: Start and restart use the shared exit codes.
    category: policy
    applies_to: OperationsCommands
    trigger: end of start or restart
    logic: 0 all running and smoke passed; 1 smoke failed; 2 some entries refused or timed out, the rest running; 3 metadata file or settings invalid; 4 infrastructure failure
    violation: n/a
    source: FR9.1
  - id: BR6.4
    statement: Restart picks up new entries in a fixed order.
    category: policy
    applies_to: OperationsCommands
    trigger: restart command
    logic: IF the job is running THEN stop it with saved state; IF it is not running (never started, stopped, or failed after BR6.5) THEN use the latest saved state, or start fresh when none exists (writes by key make re-reading safe, BR3.8); apply BR2.1–BR2.4 and the BR1.4/BR4.4 checks; start the job with the current file
    violation: if a running job cannot be stopped with saved state, nothing else changes and the command ends with exit code 4
    source: FR1.1
  - id: BR6.5
    statement: Infrastructure failures restart the job a bounded number of times.
    category: policy
    applies_to: OperationsCommands
    trigger: Kafka, the registry or the lakehouse fails while the job runs
    logic: the job restarts from saved state up to 3 times, 10 seconds apart; after that it stops with a logged error
    violation: the job is stopped with the last error logged
    source: NFR4

  # BR7 — Build and settings
  - id: BR7.1
    statement: The build enforces format, static checks, tests and coverage.
    category: policy
    applies_to: build
    trigger: every build, locally and in GitHub Actions
    logic: IF formatting, the static checker or a test fails, OR line coverage is below 80% (excluding generated and start-up/wiring code) THEN the build fails
    violation: the build fails and the change cannot land on master
    source: NFR6
  - id: BR7.2
    statement: Settings come from the environment; passwords are never committed.
    category: policy
    applies_to: RuntimeSettings
    trigger: every tool and the job at start
    logic: read each setting from the environment, then the untracked .env file, then its documented default; passwords have no default
    violation: a missing password or invalid setting stops start-up naming the setting and the expected form, exit code 3; secret values are never logged
    source: NFR7
  - id: BR7.3
    statement: Every image and dependency version is pinned.
    category: constraint
    applies_to: build, stack definition
    trigger: every change to the build or stack definition
    logic: images use exact version tags and dependencies exact versions; no "latest" or version ranges
    violation: the static check of the build files fails the build
    source: NFR8
  - id: BR7.4
    statement: Only synthetic data is used.
    category: policy
    applies_to: starter table, smoke check
    trigger: seeding the starter table and running the smoke check
    logic: all seeded and marker rows are generated values; no real or personal data
    violation: n/a
    source: project rule (synthetic data only)
```

## Rules summary

| Group | Rules | Owner |
|---|---|---|
| Metadata file | BR1.1 version and parse, BR1.2 unknown keys, BR1.3 uniqueness, BR1.4 partition within key, BR1.5 bucket count, BR1.6 defaults | MetadataCatalog |
| Capture and copy | BR2.1 what is new, BR2.2 capture and copy, BR2.3 leave captured tables alone, BR2.4 wait for schema | CaptureController |
| Applying changes | BR3.1 insert/copy, BR3.2 latest wins, BR3.3 delete, BR3.4 key change, BR3.5 tombstones, BR3.6 committed only, BR3.7 NULL, BR3.8 replay-safe | ChangeRouter, LakehouseWriter |
| Change times | BR4.1 source time, BR4.2 write time, BR4.3 10-second commits, BR4.4 reserved names | LakehouseWriter |
| Lakehouse tables | BR5.1 create at start, BR5.2 documented query | LakehouseWriter, OperationsCommands |
| Commands | BR6.1 start, BR6.2 smoke, BR6.3 exit codes, BR6.4 restart order, BR6.5 failure restarts | OperationsCommands, ConsistencyChecker |
| Build and settings | BR7.1 build gate, BR7.2 settings and secrets, BR7.3 pinned versions, BR7.4 synthetic data | build, all tools |

## Sources

- `inception/requirements-analysis/requirements.md` (FR1.1, FR1.2, FR2.1–FR2.5, FR6.1, FR7.1, FR7.3, FR9.1, NFR1, NFR4, NFR6–NFR8)
- `inception/contract-design/contract-summary.md` (C1, C3, C4, C5, C7)
- `aidlc/spaces/default/memory/project.md` (synthetic data only; pin versions; no committed secrets)
- `construction/u1-walking-skeleton/functional-design/functional-design-questions.md` [Q1] [Q2] [Q3] [Q4] [Q5]

## Assumptions & Open Questions

- [assumption] Component health timeouts are set per component in the stack definition (NFR Design picks the values).
- [assumption] BR7.3's pin check is part of the static checks in the build.
