# Functional Design — u1-walking-skeleton — Questions

Context: U1 is the walking skeleton, the smallest version that runs end to end. It covers one table (`orders`) from PostgreSQL through change capture, Kafka (Avro with the schema registry), the Flink job and Iceberg. It also includes the `cdc-control start` and `restart` commands and a smoke check. Stories: US5.5, US5.1, US1.1, US2.1, US3.1, US3.2, US3.3, US4.2. Several points accepted as risk at Contract Design land in this unit. The questions below settle the ones that need your judgement. The rest are design defaults, listed in the summary for you to correct.

## Q1. [Architect] When `restart` picks up a new table, how are its existing rows copied before its changes stream?

A. The change-capture tool copies the new table while it keeps running (an incremental snapshot started through a signal table). Copying works in chunks, interleaves with live changes without gaps or doubles, and resumes after a crash. Tables already captured are not touched (recommended)
B. Restart the capture tool with a fresh full copy of only the new table. This is simpler, but live capture of the other tables pauses while it runs
C. The Flink job reads the table directly from PostgreSQL, then switches to Kafka. We would own the hand-over logic ourselves
D. Not yet defined
X. Other (please specify)

[Answer]: A

## Q2. [Architect] The registration records (C2) arrive with U2. Until then, how does `restart` tell a new entry from one already captured?

A. It compares the metadata file with the capture tool's current list of captured tables. Any table not yet captured is new and gets its copy. No state of our own is needed, and U2 later adds the records on top (recommended)
B. U1 already creates a minimal registration table holding only the entry name and status, which U2 then extends
C. Not yet defined
X. Other (please specify)

[Answer]: A

## Q3. [Architect] The lakehouse keeps one row per primary key. Updating rows by key works only when every partition column is part of that key. How should partitioning work?

A. A partition column must be part of the primary key. Any other partitioning is refused for that entry (U2 owns the full refusal; U1 rejects it at start-up). The example becomes `bucket` on `order_id` (recommended)
B. Allow any partition column by adding it to the lakehouse row key. Rows whose partition value changes then need a delete in the old partition, which adds complexity and risks stale rows
C. Not yet defined
X. Other (please specify)

[Answer]: A

## Q4. [Architect] What do the two change-time columns mean for copied rows and for the write time?

Context: changes become visible in the lakehouse when the job commits, every few seconds. A copied row has no real change time, only the time it was read.

A. `_cdc_written_ts` is the time the job wrote the row, and commits happen every 10 seconds. The freshness check (U5) adds that interval to stay honest. Copied rows carry their read time as the source time, and freshness samples only rows changed after a measurement starts. No contract change is needed (recommended)
B. Add a third column, `_cdc_op` (insert, update or copy), so copied rows can be told apart in queries. This is an additive change to the lakehouse layout (C5)
C. Not yet defined
X. Other (please specify)

[Answer]: A

## Q5. [Architect] Where do connection settings and passwords come from?

A. Environment variables with documented defaults. Passwords sit only in an untracked `.env` file; a `.env.example` without secrets is committed. The metadata file path is a setting too (recommended)
B. A settings file in `config/` for everything except passwords, plus environment variables for passwords
C. Not yet defined
X. Other (please specify)

[Answer]: A

## Consolidated Summary Confirmation

- Copying a new table: the change-capture tool copies it while it keeps running (an incremental snapshot started through a signal table), with no gaps or doubles, and resumes after a crash. Tables already captured are not touched (Q1)
- New or known entry: `restart` compares the metadata file with the capture tool's current table list, and tables not yet captured are new. U1 keeps no state of its own (Q2)
- Partitioning: partition columns must be part of the primary key. An entry that breaks this is refused at start-up while the other entries run. The example becomes `bucket` on `order_id` (Q3)
- Change times: `_cdc_written_ts` is the time the job wrote the row. Commits happen every 10 seconds, and the freshness check adds that interval. Copied rows carry their read time as source time and are not sampled for freshness. The lakehouse layout does not change (Q4)
- Settings: environment variables with documented defaults. Passwords live only in an untracked `.env`, and a secret-free `.env.example` is committed (Q5)
- Design defaults (correct any of them):
  - The source table keeps PostgreSQL's default replica identity (its primary key). That is enough because deletes carry the old key and a key change arrives as a delete plus an insert. The capture controller adds the table to the capture publication
  - `restart` runs in this order:
    1. stop the job with saved state
    2. add new tables to capture and start their copy
    3. wait up to 2 minutes for each new table's schema to appear in the registry
    4. start the job from saved state, which creates any missing lakehouse tables from that schema
  - `start` runs in this order:
    1. bring up the pinned stack and check that each component is healthy. A component that does not come up is named, with exit code 4
    2. submit the job
    3. run the smoke check: insert a marked row in `orders`, wait up to 2 minutes for it in the lakehouse, then delete it
  - Exit codes for `start` and `restart`: 0 when everything runs, 1 when the smoke check fails, 2 when some entries were refused but the rest run, 3 when the metadata file is invalid, 4 on infrastructure failure
  - Lakehouse writes are by key and keep the latest value. A delete removes the key. Tombstones are ignored, and rolled-back transactions never appear because only committed changes are captured
  - If Kafka, the registry or the lakehouse fails, the job restarts from saved state up to 3 times, 10 seconds apart, then stops with a logged error

Does this all look correct before I generate the artifact?

- Looks correct
- Request changes

[Answer]: Looks correct
