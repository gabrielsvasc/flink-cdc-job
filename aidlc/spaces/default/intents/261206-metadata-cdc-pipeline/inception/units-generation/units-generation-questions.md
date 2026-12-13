# Units Generation — Questions

Context: 7 components (components.md), 30 stories (stories.md; US1.7, US1.8 not delivered per ADR-001, US5.5 and US5.7 not domain components). The team builds a walking skeleton first: one table end to end, inserts / updates / deletes, locally (team-practices.md). Units here are topology only; which to build first beyond the skeleton is decided in Delivery Planning.

## Q1. [Architect] How should the work be split into units?

A. Skeleton first, then by capability: U1 is a thin end-to-end slice for one table (stack, minimal catalog, capture, router, writer, smoke check); later units deepen one capability each (registration rules, change fidelity, load generator, consistency checker, operations) (recommended: matches the team's skeleton practice and keeps each unit testable end to end)
B. By deployable: platform and operations, pipeline job, generator, checker (4 units; the skeleton spans several units)
C. One unit per component (7 units; the skeleton spans five of them)
D. Not yet defined
X. Other (please specify)

[Answer]: A

## Q2. [Developer] How is the code packaged and deployed?

A. One Maven multi-module repository: a Flink job jar (catalog, router, writer), a control command-line tool (catalog, capture controller, operations commands), a generator tool and a checker tool, all started by Docker Compose (recommended: each runtime gets only what it needs; one build)
B. One Maven module with a Flink job jar and a single command-line tool with subcommands for everything else
C. Not yet defined
X. Other (please specify)

[Answer]: A

## Q3. [Architect] May units with no dependency between them be built at the same time?

Context: units without an edge between them can be built in separate copies of the project; each must then pass on its own.

A. Yes, allow parallel units where the graph permits (for example the generator and the checker)
B. No, build strictly one unit at a time in dependency order
C. Not yet defined
X. Other (please specify)

[Answer]: A

## Consolidated Summary Confirmation

- Split: skeleton first, then one capability per unit (Q1). Proposed units (all `service`):
  - U1 `u1-walking-skeleton` (L): pinned Docker Compose stack, minimal YAML catalog, capture with initial copy, router and writer for inserts, updates and deletes with the two change-time columns, start command with a smoke check, basic restart command, Maven build gate. Stories US5.1, US1.1, US2.1, US3.1–US3.3, US4.2, US5.5
  - U2 `u2-registration-rules` (M): refusals, removal, re-registration and the registration records. Stories US1.2–US1.6, part of US5.3
  - U3 `u3-change-fidelity` (L): type fidelity, many tables in one job, dropped tables, column changes. Stories US3.4–US3.8, part of US5.3
  - U4 `u4-load-generator` (M): synthetic load at a chosen rate. Story US4.1
  - U5 `u5-consistency-checker` (M): counts, keys, checksums, in-flight detection, freshness helper. Stories US4.3, US4.4, part of US4.5
  - U6 `u6-operations-and-proof` (M): crash-safe restart proof, compaction, memory limits, sustained-load and freshness runs, README. Stories US5.2, US5.4, US5.6, US4.5, US4.6, US5.7
- Dependencies: U2, U3, U4 and U5 each depend on U1. U6 depends on U2–U5
- Packaging: one Maven multi-module repository with four runtimes, all started by Docker Compose: the Flink job jar, a control command-line tool, a generator tool and a checker tool (Q2)
- Parallel: after U1, units U2–U5 may be built at the same time, each passing on its own (Q3)
- Not built by any unit: US1.7 and US1.8, which ADR-001 dropped

Does this all look correct before I generate the artifact?

- Looks correct
- Request changes

[Answer]: Looks correct
