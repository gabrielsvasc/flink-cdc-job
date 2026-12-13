# Unit ↔ Story Map

| Story | Unit ID | Units |
|---|---|---|
| US1.1 | U1 | u1-walking-skeleton |
| US1.2 | U2 | u2-registration-rules |
| US1.3 | U2 | u2-registration-rules |
| US1.4 | U2 | u2-registration-rules |
| US1.5 | U2 | u2-registration-rules |
| US1.6 | U2 | u2-registration-rules |
| US1.7 | — | none |
| US1.8 | — | none |
| US2.1 | U1 | u1-walking-skeleton |
| US3.1 | U1 | u1-walking-skeleton |
| US3.2 | U1 | u1-walking-skeleton |
| US3.3 | U1 | u1-walking-skeleton |
| US3.4 | U3 | u3-change-fidelity |
| US3.5 | U3 | u3-change-fidelity |
| US3.6 | U3 | u3-change-fidelity |
| US3.7 | U3 | u3-change-fidelity |
| US3.8 | U3 | u3-change-fidelity |
| US4.1 | U4 | u4-load-generator |
| US4.2 | U1 | u1-walking-skeleton |
| US4.3 | U5 | u5-consistency-checker |
| US4.4 | U5 | u5-consistency-checker |
| US4.5 | U5; U6 | u5-consistency-checker; u6-operations-and-proof |
| US4.6 | U6 | u6-operations-and-proof |
| US5.1 | U1 | u1-walking-skeleton |
| US5.2 | U6 | u6-operations-and-proof |
| US5.3 | U2; U3 | u2-registration-rules; u3-change-fidelity |
| US5.4 | U6 | u6-operations-and-proof |
| US5.5 | U1 | u1-walking-skeleton |
| US5.6 | U6 | u6-operations-and-proof |
| US5.7 | U6 | u6-operations-and-proof |

Reached through: interface. The callers are engineers and operators using the metadata YAML file, the command-line tools and lakehouse queries. There are no screens.

## Stories with no unit

- US1.7 and US1.8 are not delivered, per ADR-001 (metadata is read at start-up; onboarding goes through a manual restart). They are recorded as Deferred in `traceability.json`.

## Cross-cutting rows

- **US4.5:** U5 builds the freshness helper (samples, the rule), and U6 builds the measurement procedure under load.
- **US5.3:** U2 adds the refusal log lines, and U3 adds the pipeline error and manual-handling log lines.

## Implementation order within each unit

Each unit follows the team's ordering: write the end-to-end check that proves the story first, then the code, then unit tests per layer.

- **U1:** US5.5 → US5.1 → US1.1 → US2.1 → US3.1 → US3.2 → US3.3 → US4.2
- **U2:** US1.2 → US1.3 → US1.4 → US1.5 → US1.6, with US5.3 log lines alongside each
- **U3:** US3.4 → US3.5 → US3.6 → US3.7 → US3.8, with US5.3 alongside
- **U4:** US4.1
- **U5:** US4.3 → US4.4 → US4.5 (helper)
- **U6:** US5.4 → US5.2 → US5.6 → US4.5 (procedure) → US4.6 → US5.7

## Coverage verification

- All 30 stories are listed. 28 are assigned to at least one unit, and 2 (US1.7, US1.8) are assigned none for a stated reason.
- Every unit has rows: U1 has 8, U2 has 6, U3 has 6, U4 has 1, U5 has 3 and U6 has 6.
