# Logical Components — u1-walking-skeleton

Every component runs as one container in one Docker Compose stack on one machine, so the machine is the outer failure domain. Inside it, each component is its own failure domain.

| Component | Kind | Memory | Holds state | When it is down |
|---|---|---|---|---|
| PostgreSQL | Source database | 1 GB | Source tables, `cdc_control` schema, replication slot | Nothing new is captured; the slot keeps changes, so capture resumes where it stopped |
| Kafka (KRaft, 1 broker) | Messaging | 1.5 GB | Change topics (7 days), Connect positions | Capture and the job both stop; the WAL grows while the slot waits |
| Kafka Connect + capture tool | Change capture | 1.5 GB | None (positions in Kafka) | Capture stops; resumes from its saved position |
| Schema Registry | Schemas | 0.5 GB | Subjects (in a Kafka topic) | Capture and the job cannot encode or decode; both stop until it returns |
| Flink job manager | Processing control | 1 GB | Pointer to the latest saved state | The job stops; `restart` recovers it from saved state |
| Flink task manager | Processing | 3 GB | Working state in its on-disk store | The job restarts from saved state (3 attempts) |
| REST catalog | Lakehouse catalog | 0.5 GB | Table metadata pointers | Commits fail; the job restarts and retries; queries fail |
| MinIO | Object storage | 1 GB | Data files, saved job state | Commits and saves fail; the job stops |
| Control tool (`cdc-control`) | Our CLI, runs on demand | — | None | Nothing running is affected |
| CDC job | Our Flink job | (in the task manager) | Saved state | See the Flink rows |
| Smoke check | Our check, runs on demand | — | Marker row, removed after | Nothing running is affected |

## Shared resources

- **MinIO** holds both data files and saved job state. Losing it means starting fresh, which is accepted (reliability-requirements.md).
- **Kafka** holds change topics, Connect positions and schemas. It is the single most important component, and it is accepted as one broker.
- **PostgreSQL** is both the source and the home of `cdc_control`. Registration (C2) lives beside the data it describes.

## Blast radius

- **Kafka, MinIO and Schema Registry** each stop the whole pipeline.
- **Every other component** affects only its own step, and the pipeline resumes from saved positions or state when it returns.

## Sources

- `construction/u1-walking-skeleton/nfr-requirements/tech-stack-decisions.md`, `scalability-requirements.md`, `reliability-requirements.md`
- `construction/u1-walking-skeleton/functional-design/functional-spec.md` (integration points)
- `inception/contract-design/contract-summary.md` (C2, C3, C5)

## Assumptions & Open Questions

- None.
