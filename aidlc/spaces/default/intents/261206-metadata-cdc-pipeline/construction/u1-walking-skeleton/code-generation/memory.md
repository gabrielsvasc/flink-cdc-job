<!-- INVARIANT: examples are single-line HTML comments so a fresh template parses to total=0 (MEMORY_EMPTY). Do NOT un-comment or split across lines. t100 guards this. -->
> This file is kept up to date automatically while the stage runs.

## Interpretations
<!-- example: 2026-05-29T10:14:32Z — chose REST over GraphQL; the consuming team only needs CRUD, revisit if subscriptions land -->

- 2026-12-12T09:10:00Z — Resumed build: Step 1 files were present (parent POM, four module POMs, `config/checkstyle.xml`, `.mvn/jvm.config`) plus Step 2's `scripts/mvn.sh`, `ExitCode` and `ExitCodeTest`. Docker Desktop was not running; it was started so the plan's Maven container and stack could run. The Docker VM reports about 6.2 GB of memory, below the 10.6 GB of summed `mem_limit` caps (caps are ceilings, not reservations).
- 2026-12-12T09:15:00Z — NFR6.6 (security-design) says a metadata file over a size/alias/depth limit is refused with exit 2 naming the limit, while the plan maps `InvalidMetadataFileException` to exit 3. The exception carries its exit code: limit breaches give 2, unreadable/unparseable/wrong-version files give 3.
- 2026-12-12T09:20:00Z — Flink 1.20 ships SLF4J 1.7 at runtime, so `CdcLog` uses only 1.7-compatible API (MDC plus plain log calls); the fluent 2.x API would fail with NoSuchMethodError inside the job. Logback's Logstash encoder and Flink's JSON template layout both print MDC fields at top level.

## Deviations
<!-- example: 2026-05-29T10:14:32Z — skipped the optional caching layer the stage prose suggested; the dataset is small enough that it adds risk -->
- 2026-12-09T10:20:00Z — `minio/minio:RELEASE.2024-10-13T13-34-11Z` and `minio/mc:RELEASE.2024-10-08T09-37-26Z` no longer exist (Docker Hub repository gone; quay.io returns 401). Pinned the same MinIO releases as Bitnami legacy builds: `bitnamilegacy/minio:2024.10.13-debian-12-r1` and `bitnamilegacy/minio-client:2024.10.8-debian-12-r1`.
- 2026-12-09T10:20:00Z — `apache/iceberg-rest-fixture:1.7.1` was never published; the oldest tag is `1.8.1`, pinned instead. The REST protocol is compatible with the 1.7.1 client libraries.

## Tradeoffs
<!-- example: 2026-05-29T10:14:32Z — picked TDD over BDD this run; the team is unit-first and the domain is well-understood -->

## Open questions
<!-- example: 2026-05-29T10:14:32Z — confirm the retention window with compliance before the next stage hardens the schema -->
