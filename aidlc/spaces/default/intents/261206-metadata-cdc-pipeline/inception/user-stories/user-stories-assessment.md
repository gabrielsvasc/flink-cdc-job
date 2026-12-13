# User Stories — Assessment

## Decision

Execute.

## Rationale

The project is a data pipeline without a graphical interface, but it has distinct people with different goals. Requirements alone describe what the pipeline does, not who does what with it or how each of them can tell it worked:

- the engineer who registers tables (the core promise: a table is a metadata entry, not a job);
- the person who watches the demo and needs to believe the result (comparison check, freshness, querying);
- the developer who runs and keeps the local stack (one command, compaction, restarts).

Stories with Given/When/Then acceptance criteria turn the 34 functional and 9 non-functional requirements into end-to-end checks. The team writes the end-to-end check first for every piece of work (team-practices.md, Testing Posture), so these criteria become the checks.

## Factors considered

| Factor | Finding |
|---|---|
| Project type | Greenfield, multi-component data pipeline (requirements.md, Intent Analysis) |
| User-facing scope | No user interface; the "user surface" is the metadata entry, the logs, the comparison check report and lakehouse queries |
| Personas | Three distinct roles with different goals (above) |
| Complexity | Snapshot-then-stream hand-over, update/delete fidelity, onboarding while running, refusal rules (FR1–FR4) |
| Cross-team work | None — one developer (team-practices.md) |

## Where stories add the most value

- Onboarding a table by metadata alone, including the refusal paths (FR1, FR3).
- Proving fidelity: inserts, updates, deletes, existing rows, types, and the comparison check (FR2, FR7).
- Proving freshness and throughput in a way a viewer can repeat (FR6, FR8, NFR1–NFR3).
- Running the demo from one command and surviving a restart (FR9, NFR4, NFR5).
