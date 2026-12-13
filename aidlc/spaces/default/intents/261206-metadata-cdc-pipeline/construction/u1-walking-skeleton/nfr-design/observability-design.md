# Observability Design — u1-walking-skeleton

Dashboards, tracing, alerting and SLOs are out of scope for a local demo (observability-requirements.md). The design gives structured logs and clear command output.

## Structured log line (NFR9.1, NFR9.3)

Our control tool, job and smoke check log one JSON object per line:

```json
{"ts":"2026-12-08T10:00:00Z","level":"WARN","component":"control","entry":"orders","table":"public.orders","outcome":"refused","reason":"partition column not in key"}
```

- `ts`, `level` and `component` are always present.
- `entry`, `table`, `outcome` and `reason` are present whenever the line concerns a table.
- There is no field for settings values, so secrets cannot be logged through it (NFR6.4).
- A correlation field is not needed: one command run is one process, and log lines carry the entry name.

## Command output (NFR9.2)

`start` and `restart` print one line per entry, then a closing line:

```text
orders     ready
customers  refused   partition column not in key
result     exit 2 (1 entry refused)
```

## Health (NFR9.4)

Health checks are listed in reliability-design.md. `start` reports any component that is not healthy by its Compose service name.

## Sources

- `construction/u1-walking-skeleton/nfr-requirements/observability-requirements.md`
- `construction/u1-walking-skeleton/functional-design/rules.md` (BR6.1, BR6.3)
- `construction/u1-walking-skeleton/nfr-design/nfr-design-questions.md` (confirmed summary)

## Assumptions & Open Questions

- None.
