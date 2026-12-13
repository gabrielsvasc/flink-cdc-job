<!-- INVARIANT: examples are single-line HTML comments so a fresh template parses to total=0 (MEMORY_EMPTY). Do NOT un-comment or split across lines. t100 guards this. -->
> This file is kept up to date automatically while the stage runs.

## Interpretations
<!-- example: 2026-05-29T10:14:32Z — chose REST over GraphQL; the consuming team only needs CRUD, revisit if subscriptions land -->
- 2026-12-07T01:00:00Z — Put the basic restart command in U1, because US1.1's onboarding goes through a restart (ADR-001); U6 only adds the crash-safe proof (US5.2).
- 2026-12-07T01:00:00Z — Gave U1 a minimal single-key comparison for the smoke check, so later units have an oracle before U5 (user-stories review R-02).

## Deviations
<!-- example: 2026-05-29T10:14:32Z — skipped the optional caching layer the stage prose suggested; the dataset is small enough that it adds risk -->
- 2026-12-07T01:00:00Z — The plan (units, kinds, dependencies) was presented inside the summary confirmation rather than as a separate Approve Plan / Revise Plan question, so the person was not asked to approve the same thing twice.

## Tradeoffs
<!-- example: 2026-05-29T10:14:32Z — picked TDD over BDD this run; the team is unit-first and the domain is well-understood -->
- 2026-12-07T01:00:00Z — U4 depends on U1 only for the stack and build, though its code needs none of U1's; kept the edge so its end-to-end check has a stack to run on.

## Open questions
<!-- example: 2026-05-29T10:14:32Z — confirm the retention window with compliance before the next stage hardens the schema -->
- 2026-12-07T01:00:00Z — Domain-design review R-02/R-03 (schema flow to the job, re-registration state machine) carried to U2's Functional Design.
