# Bolt Plan

A **Bolt** is one build pass over a piece of the work that ends in something that runs. This plan has six Bolts, one per unit of work (Q2). The **walking skeleton** is the smallest version of the pipeline that runs end to end. It comes first, so we know the pieces connect before the real features go in (team.md, Walking Skeleton).

Construction runs stage by stage. After the skeleton, the four middle units are built side by side: each is designed and then coded in its own copy of the project (Q3). The order below is the priority for attention and review within that parallel group. The build order itself comes from the unit graph in `unit-of-work-dependency.md`.

## Sequence

| Bolt | Unit | Walking skeleton | Runs |
|---|---|---|---|
| B1 | U1 u1-walking-skeleton | Yes | Alone, first |
| B2 | U5 u5-consistency-checker | — | In parallel with B3–B5 |
| B3 | U3 u3-change-fidelity | — | In parallel with B2, B4, B5 |
| B4 | U4 u4-load-generator | — | In parallel with B2, B3, B5 |
| B5 | U2 u2-registration-rules | — | In parallel with B2–B4 |
| B6 | U6 u6-operations-and-proof | — | Alone, last |

The order follows the graph exactly: B1 has no dependencies, B2–B5 depend only on B1, and B6 depends on B2–B5. Nothing departs from the topological order.

---

## B1 — Walking skeleton (U1)

- **Walking skeleton:** yes. It proves PostgreSQL → change capture → Kafka (Avro, schema registry) → Flink → Iceberg for one table.
- **Stories:** US5.5, US5.1, US1.1, US2.1, US3.1, US3.2, US3.3, US4.2.
- **Definition of Done:**
  - One command (`cdc-control start`) brings up the pinned stack, captures `orders`, copies its existing rows and runs the smoke check, exiting 0.
  - An insert, an update and a delete on `orders` appear correctly in its lakehouse table, with `_cdc_source_ts` and `_cdc_written_ts` filled.
  - `orders` uses every supported type family (Q4). One row with NULLs, microsecond timestamps and `numeric(12,4)` values reads back unchanged through the registry path.
  - Adding a second entry to `config/tables.yaml` and running `cdc-control restart` starts replicating it, with no code change.
  - The Maven build passes in GitHub Actions: formatter, static checker, tests, and a coverage floor of at least 80%.
- **Confidence hypothesis:** the chosen stack connects end to end on one 16 GB machine, and Avro through the schema registry carries every supported type family without loss.
- **Expected demo:** run `cdc-control start`, then insert, update and delete a row in `orders` with `psql`, and query the lakehouse table to show the latest values and the deleted key gone.
- **Verification:** the start-and-smoke command is the candidate Construction Verification Command, chosen at the end of this stage.

## B2 — Consistency checker (U5)

- **Stories:** US4.3, US4.4, US4.5 (helper).
- **Definition of Done:**
  - `cdc-check compare` reports counts, keys and checksums per table, with an overall pass or fail and a JSON report.
  - Deliberate differences are caught: a missing key, an extra key, a changed value, and NULL versus an empty string.
  - It refuses to run while changes are in flight.
  - `cdc-check freshness` measures a sample and applies the freshness rule.
- **Confidence hypothesis:** a cheap, independent oracle can prove fidelity at row and value level. Every later check can rely on it.
- **Expected demo:** a clean comparison passes. Then one lakehouse value is altered by hand and the check fails, naming the key.

## B3 — Change fidelity (U3)

- **Stories:** US3.4, US3.5, US3.6, US3.7, US3.8.
- **Definition of Done:**
  - Every supported type round-trips exactly, including edge values.
  - One job replicates 10 tables.
  - A dropped source table or a non-additive column change stops only that table, with a logged reason.
  - An added nullable column appears automatically.
- **Confidence hypothesis:** the job stays exact and isolates failures per table as tables multiply. This addresses the biggest worry, type fidelity (Q4).
- **Expected demo:** 10 tables replicate. One source table is dropped, and the log names it while the other nine keep flowing.

## B4 — Load generator (U4)

- **Stories:** US4.1.
- **Definition of Done:**
  - `cdc-generate` produces a chosen mix of inserts, updates and deletes across 4–10 tables at up to 1,000 changes per second, within ±5% over a minute.
  - It uses synthetic values for every type and stops cleanly.
- **Confidence hypothesis:** one machine can produce the target load while the rest of the stack runs.
- **Expected demo:** a 1-minute run at 1,000 changes per second, with its count printed.

## B5 — Registration rules (U2)

- **Stories:** US1.2, US1.3, US1.4, US1.5, US1.6, US5.3.
- **Definition of Done:**
  - An invalid entry, a table without a key, or a table with an unsupported type is each refused with a named reason, while the others proceed.
  - Removing an entry stops replication and keeps the lakehouse data.
  - A changed target or partitioning is refused.
  - Re-registration empties the lakehouse table and copies it again cleanly.
  - Registration records survive restarts.
- **Confidence hypothesis:** the metadata lifecycle is safe, so a mistake in the file never corrupts or stops other tables.
- **Expected demo:** a file with one good and three bad entries. After `restart`, the good one replicates and the log names each bad one with its reason.

## B6 — Operations and proof (U6)

- **Stories:** US5.2, US5.4, US5.6, US4.5 (procedure), US4.6, US5.7.
- **Definition of Done:**
  - A clean stop and an abrupt kill both resume with no loss or duplicates (the comparison passes).
  - The stack runs for 10 minutes at target load within container memory limits on 16 GB.
  - The compaction command works.
  - The freshness procedure gives a pass at load, before and after 10 minutes.
  - The README lets someone else reproduce the demo.
- **Confidence hypothesis:** the success targets hold: at least 95% of changes within 60 seconds and none over 2 minutes, at 1,000 changes per second, with no loss across restarts.
- **Expected demo:** the full demo from the README. Start, load, kill and restart, compare (pass), measure freshness (pass), compact.

---

## Not planned

- US1.7 and US1.8 are not delivered (ADR-001). Onboarding goes through `cdc-control restart`, built in B1.

## Sources

- `inception/units-generation/unit-of-work.md`, `unit-of-work-dependency.md`, `unit-of-work-story-map.md`
- `inception/user-stories/stories.md`; `inception/requirements-analysis/requirements.md` (NFR1–NFR5)
- `inception/contract-design/contract-summary.md` (C1, C5, C6, C7)
- `aidlc/spaces/default/memory/team.md` (Walking Skeleton, Way of Working, Testing Posture)
- `inception/delivery-planning/delivery-planning-questions.md` [Q1] [Q2] [Q3] [Q4]

## Assumptions & Open Questions

- [assumption] Each Bolt lands on `master` as one squash commit named after it (team.md, Way of Working).
- [assumption] The contract-design findings accepted as risk (partition columns versus the row key, source replication settings) are settled in B1's and B5's Functional Design.
