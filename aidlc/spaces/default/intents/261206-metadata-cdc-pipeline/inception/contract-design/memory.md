<!-- INVARIANT: examples are single-line HTML comments so a fresh template parses to total=0 (MEMORY_EMPTY). Do NOT un-comment or split across lines. t100 guards this. -->
> This file is kept up to date automatically while the stage runs.

## Interpretations
<!-- example: 2026-05-29T10:14:32Z — chose REST over GraphQL; the consuming team only needs CRUD, revisit if subscriptions land -->
- 2026-12-07T01:30:00Z — The person chose Avro with a schema registry over the recommended JSON-with-schema; this settles the domain-design review's schema-flow gap (R-02) via the registry.
- 2026-12-07T01:30:00Z — Put the change-time column names and exit codes in the common module as shared constants, addressing the domain-design review's ownership gap.

## Deviations
<!-- example: 2026-05-29T10:14:32Z — skipped the optional caching layer the stage prose suggested; the dataset is small enough that it adds risk -->
- 2026-12-07T01:30:00Z — The person chose Confluent Schema Registry (source-available) over Apicurio; recorded as an accepted exception to team.md's "free and open-source tools only", confirmed in the summary.

## Tradeoffs
<!-- example: 2026-05-29T10:14:32Z — picked TDD over BDD this run; the team is unit-first and the domain is well-understood -->
- 2026-12-07T01:30:00Z — Registry compatibility set to BACKWARD so added optional columns pass but drops and retypes are rejected, matching US3.7/US3.8.

## Open questions
<!-- example: 2026-05-29T10:14:32Z — confirm the retention window with compliance before the next stage hardens the schema -->
- 2026-12-07T01:30:00Z — Team practice says free and open-source only; a durable note about the registry exception may belong in project memory later.
