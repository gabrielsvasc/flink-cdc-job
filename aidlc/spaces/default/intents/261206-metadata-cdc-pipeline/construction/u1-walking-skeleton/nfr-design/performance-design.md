# Performance Design — u1-walking-skeleton

There is no caching, CDN or pagination: this is a streaming pipeline with no request path. Performance comes from a short, fixed commit cycle, chunked copying and a settable parallelism.

| Target | Design |
|---|---|
| NFR1.1 visibility cycle | The job commits to Iceberg at each saved state, every 10 seconds (`CDC_COMMIT_INTERVAL`). One setting drives both, so they cannot drift apart. |
| NFR1.2 smoke time | The smoke check polls the lakehouse table every 2 seconds through the query surface. Each phase has a 120-second deadline, and its elapsed time is printed. |
| NFR1.3 freshness budget | The budget is split as: up to 10 s for the commit cycle, about 50 s for capture, Kafka and processing. U6 measures the real split. |
| NFR2.1 copy speed | The capture tool copies in chunks of 1,024 rows, interleaved with live changes. 10,000 rows is 10 chunks, well inside 2 minutes. The chunk size is a setting. |

## Resource use

- Kafka producer batching and compression keep the capture tool's defaults; they are tuned in U6 only if NFR1 fails.
- The Iceberg writer writes one data file per commit per parallel writer. Small files are accepted in the skeleton; compaction is out of scope.

## Sources

- `construction/u1-walking-skeleton/nfr-requirements/performance-requirements.md`
- `construction/u1-walking-skeleton/functional-design/functional-spec.md` (WF5)
- `construction/u1-walking-skeleton/nfr-design/nfr-design-questions.md` (confirmed summary)

## Assumptions & Open Questions

- [assumption] The 50-second share for capture and processing is an estimate, not a measurement. U6 replaces it with measured values.
