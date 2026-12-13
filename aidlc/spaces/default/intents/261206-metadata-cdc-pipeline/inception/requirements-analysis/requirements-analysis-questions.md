# Requirements Analysis — Questions

Context carried from earlier stages (not asked again): a metadata-driven CDC pipeline (PostgreSQL → Kafka → Flink → Iceberg), Java, local only, synthetic data, 4–10 tables, inserts / updates / deletes reproduced, 1-minute freshness at up to ~1,000 changes per second, added columns automatic (Could), onboarding while running (Should, restart fallback only if the experiment fails), comparison check and manual freshness measurement in scope, monitoring out. These questions settle what the requirements need to be testable.

## Q1. [Product owner] What is the upper bound for "a newly registered table starts replicating within minutes"?

Context: the intent statement left "within minutes" open; the onboarding requirement needs a number to pass or fail.

A. 2 minutes
B. 5 minutes
C. 10 minutes
D. Not yet defined
X. Other (please specify)

[Answer]: A

## Q2. [Product owner] How is "visible within 1 minute" judged when freshness is measured by hand?

Context: a single measurement can be lucky; the requirement needs a pass rule.

A. Every change in a measured sample (e.g. 20 changes) is visible within 60 seconds
B. 95% of the measured changes are visible within 60 seconds, none beyond 2 minutes
C. The average delay of the measured changes is under 60 seconds
D. Not yet defined
X. Other (please specify)

[Answer]: B

## Q3. [Architect] What must a metadata entry for a table specify?

Context: this is what an engineer writes to onboard a table; more options mean more work.

A. Only the source table and its target lakehouse table; the key comes from the source primary key, all columns are copied
B. A, plus choosing which columns to copy
C. A, plus per-table options such as how the lakehouse table is partitioned
D. Not yet defined
X. Other (please specify)

[Answer]: C

## Q4. [Architect] When a table is registered and its source already holds rows, what happens to those rows?

Context: copying existing rows first (a snapshot) is needed for the lakehouse table to match its source; capturing only new changes is simpler but leaves the tables different.

A. Existing rows are copied first, then changes follow — the lakehouse table matches the source
B. Only changes made after registration are captured
C. Not yet defined
X. Other (please specify)

[Answer]: A

## Q5. [Architect] What happens to a registered source table with no primary key?

Context: reproducing updates and deletes needs a key per row.

A. Registration is refused with a clear message naming the table
B. It is replicated as an append-only history instead
C. Out of scope — all demo tables have a primary key
D. Not yet defined
X. Other (please specify)

[Answer]: A

## Q6. [Product owner] What happens when a table's metadata entry is removed?

A. Replication stops; the lakehouse table and its data stay
B. Replication stops and the lakehouse table is deleted
C. Out of scope for the first version
D. Not yet defined
X. Other (please specify)

[Answer]: A

## Q7. [Quality engineer] How thoroughly does the comparison check compare a source table with its lakehouse table?

A. Every row and every column value
B. Row counts and the set of primary keys
C. Row counts only
D. Not yet defined
X. Other (please specify)

[Answer]: B

## Q8. [Developer] Which PostgreSQL column types must be supported?

Context: some types (JSON, arrays) are harder to carry into the lakehouse.

A. Common types: integers, numeric, text / varchar, boolean, date, timestamp (with and without time zone)
B. A, plus uuid, json / jsonb and arrays
C. Only the types the synthetic generator uses
D. Not yet defined
X. Other (please specify)

[Answer]: A

## Q9. [Quality engineer] How are updates proven, given the comparison check looks at row counts and primary keys only?

Context: counts and keys (Q7) catch missing or extra rows, but not an update that never arrived (the row exists with old values). The fidelity goal says each lakehouse table matches its source.

A. Keep the check as is; correct updates are proven by automated tests instead
B. Add a per-row checksum of the column values to the check, so changed values are caught without comparing every column by hand
C. Change the check to compare every row and every column value
D. Not yet defined
X. Other (please specify)

[Answer]: B

## Consolidated Summary Confirmation

- Onboarding bound: a newly registered table starts replicating within 2 minutes (Q1)
- Freshness pass rule: of the measured changes, 95% are visible within 60 seconds and none take longer than 2 minutes (Q2)
- Metadata entry: source table, target lakehouse table, plus per-table options such as partitioning; key from the source primary key, all columns copied (Q3)
- Existing rows: copied first when a table is registered, then changes follow, so the lakehouse table matches the source (Q4)
- No primary key: registration is refused with a clear message naming the table (Q5)
- Removing a metadata entry: replication stops; the lakehouse table and its data stay (Q6)
- Comparison check: row counts and the set of primary keys (Q7), plus a per-row checksum of column values to catch missed updates (Q9)
- Column types: integers, numeric, text / varchar, boolean, date, timestamp with and without time zone (Q8)

Does this all look correct before I generate the artifact?

- Looks correct
- Request changes

[Answer]: Looks correct
