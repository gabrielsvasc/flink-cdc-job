<!-- INVARIANT: examples are single-line HTML comments so a fresh template parses to total=0 (MEMORY_EMPTY). Do NOT un-comment or split across lines. t100 guards this. -->
> This file is kept up to date automatically while the stage runs.

## Interpretations
<!-- example: 2026-05-29T10:14:32Z — chose REST over GraphQL; the consuming team only needs CRUD, revisit if subscriptions land -->
- 2026-12-07T00:20:00Z — Person chose a YAML file read at start-up over the recommended streamed metadata table; asked follow-up Q5, they chose a manual restart command, so US1.7, US1.8 and the onboarding experiment drop out (ADR-001).

## Deviations
<!-- example: 2026-05-29T10:14:32Z — skipped the optional caching layer the stage prose suggested; the dataset is small enough that it adds risk -->
- 2026-12-07T00:20:00Z — Where registration records live (needed for US1.6) was not asked; recorded as ADR-005 with status Proposed and marked [assumption].

## Tradeoffs
<!-- example: 2026-05-29T10:14:32Z — picked TDD over BDD this run; the team is unit-first and the domain is well-understood -->
- 2026-12-07T00:20:00Z — Smoke check routed through ConsistencyChecker so the checker exists from the walking skeleton on (also addresses the user-stories review concern that early stories had no oracle).

## Open questions
<!-- example: 2026-05-29T10:14:32Z — confirm the retention window with compliance before the next stage hardens the schema -->
- 2026-12-07T00:20:00Z — team.md Walking Skeleton still says the onboarding experiment runs first; it no longer applies after ADR-001.
