# Observability Requirements — u1-walking-skeleton

Monitoring dashboards are out of scope (scope document). Failures must still be visible without one (NFR9): through structured logs and the commands' own output.

| ID | Requirement | Pass / fail criterion | Source |
|---|---|---|---|
| NFR9.1 | Every refusal and error names its table. | Each refused, rejected or timed-out entry, and each job error, is logged as one structured line with the entry name, source table, outcome and reason. A test reads the log and finds the entry name for each case. | NFR9 |
| NFR9.2 | Commands report each entry's outcome. | `start` and `restart` print one line per entry (ready, refused, rejected or timed out, with the reason), then an overall line with the exit code (BR6.3). | NFR9, rules.md BR6.3 |
| NFR9.3 | Logs are structured and safe. | Our tools and the job write logs as one JSON object per line, with a timestamp, level, component and entry name where it applies. No secret appears in any log (NFR6.4). | NFR9, NFR6 |
| NFR9.4 | Health is checkable per component. | Every container in the stack definition has a health check. `start` uses those health checks to name a component that did not come up (BR6.1). | NFR9, rules.md BR6.1 |

## Signals

| Signal | Where | Used by |
|---|---|---|
| Entry outcome lines | `start`/`restart` output | The operator, and end-to-end tests |
| Structured log lines | Container logs (`docker compose logs`) | The operator, and tests checking NFR9.1 |
| Job running or failed | Flink's job status | `restart` (BR6.4) |
| Smoke phase times | Smoke check output | NFR1.2 |

SLOs and alert thresholds do not apply to a local demo with no on-call. The freshness and throughput measures are U5's and U6's.

## Sources

- `inception/requirements-analysis/requirements.md` (NFR9; scope: monitoring out)
- `construction/u1-walking-skeleton/functional-design/rules.md` (BR6.1, BR6.3), `functional-spec.md` (WF3)
- `construction/u1-walking-skeleton/nfr-requirements/nfr-requirements-questions.md` (confirmed summary)

## Assumptions & Open Questions

- [assumption] The logs of third-party components (Kafka, Flink, Debezium) keep their own format. Only our code follows NFR9.3.
