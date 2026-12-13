# Monitoring Design — u1-walking-skeleton

There is no metrics stack, alerting or on-call: dashboards are out of scope for a local demo (scope document). Monitoring means health checks, structured logs, command output and the smoke check's timings (observability-design.md).

## Metrics & KPIs

| Metric | Source | Threshold | Why it matters |
|---|---|---|---|
| Container health | Compose health checks | All healthy within 3 minutes of `start` | BR6.1; names the component that failed to come up |
| Smoke phase time | Smoke check output | Each phase 120 s or less | NFR1.2 |
| Out-of-memory kills and restarts | Container state after `verify.sh` | 0 | NFR5.2 |
| Job state | Flink REST `/jobs/overview` | `RUNNING` after `start` | BR6.4 restart logic |

## Alerts

| Alert | Condition | Severity | Routes to |
|---|---|---|---|
| None: no alerting in a local demo | — | — | Failures show in command exit codes and logs |

## SLIs / SLOs

| SLI | SLO target | Measurement window |
|---|---|---|
| Not applicable in U1. The freshness and throughput SLIs (NFR1, NFR3) are measured in U5 and U6 | — | — |

## Logs & Tracing

- **Log destinations:**
  - our components write JSON lines to stdout, read with `docker compose logs`
  - third-party components keep their own log formats
- **Job logging setup:** the Flink job uses the cluster's logging, set to a JSON layout through a log configuration file shipped in our Flink image
- **Tracing:** none. Each command run is one process, and lines carry the entry name
- **Dashboards:** none

## Sources

- `construction/u1-walking-skeleton/nfr-design/observability-design.md`, `reliability-design.md`, `scalability-design.md`
- `construction/u1-walking-skeleton/nfr-requirements/observability-requirements.md`

## Assumptions & Open Questions

- None.
