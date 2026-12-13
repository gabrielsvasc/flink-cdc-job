# Security Requirements — u1-walking-skeleton

**Deployment shape:** a single-user demo on one local machine with synthetic data only. Nothing is exposed to a network. There are no end users, tenants or personal data, so authentication of people, per-object authorisation and tenant isolation do not apply. What matters is that no secret leaks into the repository, every port stays on the machine, and every component uses no more rights than it needs.

| ID | Requirement | Pass / fail criterion | Source |
|---|---|---|---|
| NFR6.1 | Services are reachable only from the local machine. | Every published port in the stack definition binds to `127.0.0.1`. A build check fails on any port published without a host address. | NFR6, constraint: local only |
| NFR6.2 | Secrets never enter the repository. | All passwords and storage keys come from environment variables or the untracked `.env` file (BR7.2). `.env` is listed in `.gitignore`. The committed `.env.example` holds names and placeholder values only. A secret scan in the build finds no credential. | NFR6, project.md Forbidden, rules.md BR7.2 |
| NFR6.3 | Each component uses least privilege in PostgreSQL. | There are three database users. A capture user has replication rights and read access to captured tables only. A checker user is read-only. A setup user creates the starter table and writes the smoke check's marker row. No tool uses the superuser after setup. | NFR6 |
| NFR6.4 | Secrets are never written out. | No log line, command output or error message contains a password or storage key. Settings marked secret are masked when the effective settings are printed. | NFR6, rules.md BR7.2 |
| NFR6.5 | Only synthetic data is loaded. | The starter table's seed rows and the smoke check's marker row are generated values. No file of real data exists in the repository. | NFR6, project.md Forbidden, rules.md BR7.4 |
| NFR6.6 | Inputs at the boundary are validated. | The metadata file is parsed with safe settings: no custom types and no anchors expanding beyond a size limit. Entries are validated against C1 before use (BR1.1–BR1.5). Table and column names from the file are never pasted into SQL text; they are checked against the source catalog first. | construction.md Security, rules.md BR1.x |

## Threats considered

| Threat | Mitigation | Residual risk |
|---|---|---|
| A secret committed by mistake | NFR6.2: `.gitignore`, `.env.example` and the build's secret scan | Low |
| Another device on the network reaches a service | NFR6.1: every port bound to localhost | Low |
| A crafted metadata file injects SQL or exhausts memory | NFR6.6: safe parsing, validation, names checked against the catalog | Low |
| Traffic between containers read in transit | Not mitigated. There is no TLS inside the local Docker network | Accepted: local, synthetic, single-user demo |
| A compromised component uses broad database rights | NFR6.3: least-privilege users | Low |

## Sources

- `inception/requirements-analysis/requirements.md` (NFR6, constraints)
- `aidlc/spaces/default/memory/project.md` (Forbidden: real data, committed secrets); `phases/construction.md` (Security)
- `construction/u1-walking-skeleton/functional-design/rules.md` (BR1.1–BR1.5, BR7.2, BR7.4)
- `construction/u1-walking-skeleton/nfr-requirements/nfr-requirements-questions.md` (confirmed summary)

## Assumptions & Open Questions

- [assumption] The MinIO and schema registry admin interfaces are covered by NFR6.1 like every other port.
