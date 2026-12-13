<!-- INVARIANT: examples are single-line HTML comments so a fresh template parses to total=0 (MEMORY_EMPTY). Do NOT un-comment or split across lines. t100 guards this. -->
> This file is kept up to date automatically while the stage runs.

## Interpretations
<!-- example: 2026-05-29T10:14:32Z — chose REST over GraphQL; the consuming team only needs CRUD, revisit if subscriptions land -->
- 2026-12-08T10:40:00Z — Used Q1 to resolve the NFR Requirements review's Major point on capture rights rather than leaving it open.

## Deviations
<!-- example: 2026-05-29T10:14:32Z — skipped the optional caching layer the stage prose suggested; the dataset is small enough that it adds risk -->

## Tradeoffs
<!-- example: 2026-05-29T10:14:32Z — picked TDD over BDD this run; the team is unit-first and the domain is well-understood -->
- 2026-12-08T10:40:00Z — Person chose an on-disk state store over in-memory; its working memory is capped by Flink managed memory inside the 3 GB task manager.

## Open questions
<!-- example: 2026-05-29T10:14:32Z — confirm the retention window with compliance before the next stage hardens the schema -->
- 2026-12-08T10:40:00Z — Whether the capture tool needs write access to the signal table for watermarks; confirm against the pinned version.
- 2026-12-08T10:40:00Z — The traceability seed listed no NFR7/8/9 sub-IDs; they are covered in tech-stack-decisions and observability-design but not traced here.
