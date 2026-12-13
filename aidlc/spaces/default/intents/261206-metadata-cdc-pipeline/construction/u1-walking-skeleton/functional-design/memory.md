<!-- INVARIANT: examples are single-line HTML comments so a fresh template parses to total=0 (MEMORY_EMPTY). Do NOT un-comment or split across lines. t100 guards this. -->
> This file is kept up to date automatically while the stage runs.

## Interpretations
<!-- example: 2026-05-29T10:14:32Z — chose REST over GraphQL; the consuming team only needs CRUD, revisit if subscriptions land -->
- 2026-12-07T12:50:00Z — Read AC1.1.4 (unknown option refused) as U1's own minimal check, since US1.1 maps only to U1; U2 extends the refusal reasons.
- 2026-12-07T12:50:00Z — AC3.3.4 (comparison proves deletes) is met in U1 by the smoke check's delete phase; the full comparison is U5's.

## Deviations
<!-- example: 2026-05-29T10:14:32Z — skipped the optional caching layer the stage prose suggested; the dataset is small enough that it adds risk -->
- 2026-12-07T12:50:00Z — The C1 example (day on created_at) contradicts the partition-within-key rule; the design narrows it to bucket on order_id without a contract version bump.

## Tradeoffs
<!-- example: 2026-05-29T10:14:32Z — picked TDD over BDD this run; the team is unit-first and the domain is well-understood -->
- 2026-12-07T12:50:00Z — Stateless new-entry detection (compare with the capture list) means refused or timed-out entries are retried on every restart; acceptable until U2's records.
- 2026-12-07T12:50:00Z — Default replica identity keeps WAL small; updates carry no before image, which nothing in U1 needs.

## Open questions
<!-- example: 2026-05-29T10:14:32Z — confirm the retention window with compliance before the next stage hardens the schema -->
- 2026-12-07T12:50:00Z — Incremental snapshot ordering against live changes must be confirmed for the pinned capture-tool version in Code Generation.
