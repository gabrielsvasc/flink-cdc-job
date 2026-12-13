<!-- INVARIANT: examples are single-line HTML comments so a fresh template parses to total=0 (MEMORY_EMPTY). Do NOT un-comment or split across lines. t100 guards this. -->
> This file is kept up to date automatically while the stage runs.

## Interpretations
<!-- example: 2026-05-29T10:14:32Z — chose REST over GraphQL; the consuming team only needs CRUD, revisit if subscriptions land -->
- 2026-12-06T23:14:05Z — "Part of the first version" (Q5) was split into Must and Should: the lakehouse query capability is Must because measuring freshness by hand (Q8) depends on it; the README is Should.
- 2026-12-06T23:14:05Z — The intent's "onboarding without interruption" success metric is kept as a target but is Should, not Must, because Q1 lets it slip; flagged in the scope document so it is not silently dropped.

## Deviations
<!-- example: 2026-05-29T10:14:32Z — skipped the optional caching layer the stage prose suggested; the dataset is small enough that it adds risk -->

## Tradeoffs
<!-- example: 2026-05-29T10:14:32Z — picked TDD over BDD this run; the team is unit-first and the domain is well-understood -->
- 2026-12-06T23:14:05Z — Asked a follow-up (Q8) instead of generating: with monitoring and the comparison check both out, the freshness and match success metrics had no means of proof; the person brought the comparison check back.
- 2026-12-06T23:14:05Z — Used MoSCoW plus a dependency-ordered sequence rather than WSJF/RICE scores; one stakeholder and a few weeks make numeric scoring noise.

## Open questions
<!-- example: 2026-05-29T10:14:32Z — confirm the retention window with compliance before the next stage hardens the schema -->
