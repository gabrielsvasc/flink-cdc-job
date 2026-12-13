# Units of Work

Topology only: what each unit owns and delivers. Which unit to build after the walking skeleton, and why, is decided in Delivery Planning. Sources: `components.md`, `decisions.md` (ADR-001 to ADR-006), `requirements.md`, `stories.md`, `units-generation-questions.md` (Q1–Q3, confirmed plan).

## Units

| Unit ID | Directory | Kind | Complexity | Deployment model | Components touched |
|---|---|---|---|---|---|
| U1 | u1-walking-skeleton | service | L | Shared: all four runtimes, minimal | MetadataCatalog, CaptureController, ChangeRouter, LakehouseWriter, ConsistencyChecker (smoke), OperationsCommands |
| U2 | u2-registration-rules | service | M | Embedded in the control tool and the job | MetadataCatalog, CaptureController, LakehouseWriter |
| U3 | u3-change-fidelity | service | L | Embedded in the Flink job | ChangeRouter, LakehouseWriter |
| U4 | u4-load-generator | service | M | Standalone generator tool | LoadGenerator |
| U5 | u5-consistency-checker | service | M | Standalone checker tool | ConsistencyChecker |
| U6 | u6-operations-and-proof | service | M | Embedded in the control tool and the stack definition | OperationsCommands |

**Packaging (Q2):** one Maven multi-module repository builds four runtimes, all started by Docker Compose:

- the **Flink job jar**, holding MetadataCatalog (read side), ChangeRouter and LakehouseWriter;
- the **control tool**, holding MetadataCatalog, CaptureController and OperationsCommands;
- the **generator tool**, holding LoadGenerator;
- the **checker tool**, holding ConsistencyChecker.

Shared code, such as metadata parsing and the names of the change-time columns, lives in a common module. The unit that first needs a piece of shared code creates it.

## U1 — u1-walking-skeleton

- **Description:** a thin end-to-end slice that works for one table. It proves the pieces connect before the real features go in (team-practices.md, Walking Skeleton).
- **Responsibilities:**
  - A Docker Compose stack running PostgreSQL, Kafka with the change-capture tool, Flink and Iceberg, with pinned versions (NFR8).
  - A Maven multi-module skeleton: formatter, static checker, coverage floor and a GitHub Actions build (US5.5).
  - Minimal MetadataCatalog: parse the YAML file and accept a well-formed entry.
  - Minimal CaptureController: add the table to capture and request the copy of its existing rows (US2.1).
  - ChangeRouter and LakehouseWriter for inserts, updates and deletes on one table, including the two change-time columns (US3.1–US3.3, US4.2).
  - OperationsCommands:
    - start command with a smoke check, a single-key comparison through a minimal ConsistencyChecker (US5.1);
    - basic restart command (stop with saved state, run the controller, start from saved state), which is how a new entry is picked up (ADR-001, US1.1).
- **Delivers:** the candidate Construction Verification Command. One command starts the stack, writes rows (including an update and a delete) and shows the result in the lakehouse.
- **Notes:** keep each component minimal. Refusals, type fidelity, multi-table load and the full checker are later units. The smoke check's minimal comparison also gives later units an oracle from the start.

## U2 — u2-registration-rules

- **Description:** the registration lifecycle and its refusals.
- **Responsibilities:**
  - MetadataCatalog: structural refusals (US1.2), the registration records in the PostgreSQL control schema (ADR-005), removal (US1.5), refused edits and re-registration (US1.6).
  - CaptureController: refuse a missing table, a table without a primary key, or a table with unsupported types (US1.2–US1.4).
  - LakehouseWriter: empty the table on re-registration (US1.6).
  - Log lines for every refusal (US5.3).
- **Notes:**
  - The re-registration state machine (who sets each status, and crash recovery between "empty" and "copy") is settled in this unit's Functional Design. It was left open by the domain-design review.
  - Where the job reads the source schema from is also settled there.

## U3 — u3-change-fidelity

- **Description:** exact, isolated replication across many tables.
- **Responsibilities:**
  - Type fidelity: NULL versus empty string, microsecond timestamps, exact numeric (US3.4).
  - 4–10 tables in one job (US3.5).
  - A dropped source table stops only that table (US3.6).
  - A non-additive column change is reported (US3.7).
  - An added column is picked up automatically (US3.8, Could).
  - Pipeline error log lines (US5.3).
- **Notes:** all of this lives in the Flink job. This unit is tested with the U1 stack and the U1 smoke-level comparison.

## U4 — u4-load-generator

- **Description:** synthetic load at a chosen rate.
- **Responsibilities:** the demo source tables, synthetic values for every supported type, and a chosen mix of operations up to 1,000 changes per second within ±5%, with a clean stop (US4.1).
- **Notes:** it knows nothing about the pipeline and writes only to PostgreSQL (C-R1: synthetic data only).

## U5 — u5-consistency-checker

- **Description:** the oracle that compares source and lakehouse.
- **Responsibilities:**
  - In-flight detection (US4.3).
  - Count and key comparison (US4.3).
  - Per-row checksum that excludes the change-time columns and tells NULL from an empty string (US4.4).
  - Check report with an overall pass or fail.
  - Freshness helper that lists samples and applies the freshness rule (US4.5).
- **Notes:** stays independent of pipeline code except the shared column-name constants.

## U6 — u6-operations-and-proof

- **Description:** operating the stack and proving the targets under load.
- **Responsibilities:**
  - Crash-safe restart proof, clean and abrupt (US5.2).
  - Container memory limits and a 10-minute run on 16 GB (US5.4).
  - Compaction command (US5.6).
  - Freshness measurement procedure and the sustained-load run (US4.5, US4.6).
  - README with the architecture, how to run the demo, and the manual procedures (US5.7).
- **Notes:** needs the generator (U4), the checker (U5) and the full pipeline behaviour (U2, U3).

## Not built by any unit

- US1.7 (live onboarding) and US1.8 (automatic restart): not delivered, per ADR-001. Onboarding goes through U1's restart command.

## Sources

- `inception/domain-design/components.md`, `decisions.md`
- `inception/requirements-analysis/requirements.md`
- `inception/user-stories/stories.md`
- `inception/practices-discovery/team-practices.md` (Walking Skeleton, Testing Posture)
- `inception/units-generation/units-generation-questions.md` [Q1] [Q2] [Q3]

## Assumptions & Open Questions

- [assumption] Shared code lives in a common Maven module created by the first unit that needs it.
- Open, for Functional Design of U2: the re-registration state machine and its crash recovery, and how the source schema reaches the job (domain-design review R-02, R-03).
