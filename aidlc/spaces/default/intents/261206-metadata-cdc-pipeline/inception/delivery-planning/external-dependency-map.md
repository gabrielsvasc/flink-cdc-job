# External Dependency Map

A **Bolt** is one build pass over a piece of the work that ends in something that runs (B1–B6 in `bolt-plan.md`). This file lists anything outside the project that could hold a Bolt up.

The project is fully self-contained: it runs locally, uses synthetic data only, and has no other team, partner API, data window or approval lead time. The only outside inputs are public software artefacts.

| Dependency | Owner | Lead time | Blocks | If it slips |
|---|---|---|---|---|
| Public container images (PostgreSQL, Kafka, the change-capture tool, Confluent Schema Registry, Flink, Iceberg catalog and storage) at pinned versions | Upstream projects / public registries | Download time only | B1 (and every later Bolt) | Use cached images; versions are pinned (project.md Mandated rule) |
| Maven Central dependencies (Flink, Iceberg, Avro, Kafka clients) at pinned versions | Upstream projects | Download time only | B1 | The local Maven cache keeps working builds |
| GitHub Actions runners (free tier) | GitHub | None | Landing each Bolt on `master` (team.md) | Run the same Maven build locally and land once CI is back |
| Confluent Schema Registry licence (Confluent Community License: free, source-available) | Confluent | None | B1 | Accepted exception (contract-design Q5). Apicurio Registry is the open-source fallback with a compatible API |

## Sources

- `inception/contract-design/contract-summary.md` (C3, C4, licence note)
- `aidlc/spaces/default/memory/team.md` (Deployment, Way of Working); `project.md` (pin versions)
- `ideation/feasibility/constraint-register.md`

## Assumptions & Open Questions

- [assumption] Internet access is available when images and dependencies are first pulled.
