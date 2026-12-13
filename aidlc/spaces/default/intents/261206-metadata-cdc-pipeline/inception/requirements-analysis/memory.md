<!-- INVARIANT: examples are single-line HTML comments so a fresh template parses to total=0 (MEMORY_EMPTY). Do NOT un-comment or split across lines. t100 guards this. -->
> This file is kept up to date automatically while the stage runs.

## Interpretations
<!-- example: 2026-05-29T10:14:32Z — chose REST over GraphQL; the consuming team only needs CRUD, revisit if subscriptions land -->
- 2026-12-06T23:40:00Z — Corner-sweep defaults (invalid entry refused, unsupported type refused, non-additive column change reported, check runs quiesced, throughput/no-backlog, restart loses nothing, error logging) were written as requirements marked [assumption] instead of asked; they are sensible defaults the person can correct at the gate.
- 2026-12-06T23:40:00Z — FR6.1 includes source-change and lakehouse-visibility timestamps because manual freshness measurement (FR8) is impossible without them.

## Deviations
<!-- example: 2026-05-29T10:14:32Z — skipped the optional caching layer the stage prose suggested; the dataset is small enough that it adds risk -->

## Tradeoffs
<!-- example: 2026-05-29T10:14:32Z — picked TDD over BDD this run; the team is unit-first and the domain is well-understood -->
- 2026-12-06T23:40:00Z — Asked follow-up Q9: counts plus key sets (Q7) could not prove updates, which the fidelity goal requires; the person chose a per-row checksum.

## Open questions
<!-- example: 2026-05-29T10:14:32Z — confirm the retention window with compliance before the next stage hardens the schema -->
