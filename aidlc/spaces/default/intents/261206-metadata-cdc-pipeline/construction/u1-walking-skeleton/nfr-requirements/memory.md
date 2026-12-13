<!-- INVARIANT: examples are single-line HTML comments so a fresh template parses to total=0 (MEMORY_EMPTY). Do NOT un-comment or split across lines. t100 guards this. -->
> This file is kept up to date automatically while the stage runs.

## Interpretations
<!-- example: 2026-05-29T10:14:32Z — chose REST over GraphQL; the consuming team only needs CRUD, revisit if subscriptions land -->
- 2026-12-08T10:10:00Z — Read the skeleton's NFR scope as fixing settings and budgets (commit interval, memory, parallelism) while leaving load proofs (NFR1, NFR3) to U6.
- 2026-12-08T10:10:00Z — Treated Debezium on Kafka Connect as already decided by the C3 envelope rather than asking again.

## Deviations
<!-- example: 2026-05-29T10:14:32Z — skipped the optional caching layer the stage prose suggested; the dataset is small enough that it adds risk -->
- 2026-12-08T10:10:00Z — The library documentation service rejected its API key; version lines were chosen without it and exact compatibility is deferred to Code Generation.

## Tradeoffs
<!-- example: 2026-05-29T10:14:32Z — picked TDD over BDD this run; the team is unit-first and the domain is well-understood -->
- 2026-12-08T10:10:00Z — No TLS inside the local Docker network, accepted for a synthetic single-user demo; ports bound to localhost instead.

## Open questions
<!-- example: 2026-05-29T10:14:32Z — confirm the retention window with compliance before the next stage hardens the schema -->
- 2026-12-08T10:10:00Z — functional-design rules.md cites NFR6 for the build gate (BR7.1) and NFR7 for secrets (BR7.2); requirements.md numbers them the other way round. To raise at the stage gate.
