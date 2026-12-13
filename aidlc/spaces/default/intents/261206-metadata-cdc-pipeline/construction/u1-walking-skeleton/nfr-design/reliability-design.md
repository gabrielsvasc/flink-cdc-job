# Reliability Design — u1-walking-skeleton

There are no circuit breakers or failover: there is nothing to fail over to on one machine. Reliability rests on saved state, re-readable topics, writes by key and bounded restarts.

| Target | Design |
|---|---|
| NFR4.1 saved state, exactly once | Flink saves state every 10 s, in exactly-once mode, to MinIO (`s3://cdc-state/checkpoints`). State is kept in an on-disk store on the task manager (Q2). The Iceberg sink commits only when a save completes, so a failed save rolls back the open commit. The last 3 saved states are kept, and the latest is kept when the job is stopped. |
| NFR4.2 re-readable topics | Change topics are created with 7-day retention (`CDC_TOPIC_RETENTION`). The capture tool keeps its replication slot, and its positions live in Kafka Connect's own topics. |
| NFR4.3 bounded restarts | Flink's fixed-delay restart strategy: 3 attempts, 10 s apart. After the third failure, the job fails and the error is logged with the entry and table (NFR9.1). `restart` then recovers it (NFR4.5). |
| NFR4.4 no duplicates | The Iceberg sink runs in upsert mode with the primary key as the identifier field. Re-read changes overwrite the same key instead of adding rows (BR3.8). |
| NFR4.5 restart from any state | `restart` reads the job state through Flink's REST interface. If the job is running, it stops it with a saved state. Otherwise it uses the latest saved state found in MinIO, or starts fresh when there is none (BR6.4). |

## Health checks

| Component | Check |
|---|---|
| PostgreSQL | `pg_isready` |
| Kafka | Broker metadata request |
| Kafka Connect | REST `/connectors` answers |
| Schema Registry | REST `/subjects` answers |
| Flink job manager | REST `/overview` answers |
| Flink task manager | Registered with the job manager (checked by `start`) |
| REST catalog | `/v1/config` answers |
| MinIO | `/minio/health/live` |

`start` waits up to 3 minutes for all health checks, then names any component still unhealthy (BR6.1).

## Backup and recovery

There are no backups. Recovery means recreating volumes, then running `start` (reliability-requirements.md).

## Sources

- `construction/u1-walking-skeleton/nfr-requirements/reliability-requirements.md`
- `construction/u1-walking-skeleton/functional-design/rules.md` (BR3.8, BR6.1, BR6.4, BR6.5)
- `inception/contract-design/contract-summary.md` (C3)
- `construction/u1-walking-skeleton/nfr-design/nfr-design-questions.md` [Q2] and the confirmed summary

## Assumptions & Open Questions

- [assumption] The 3-minute start wait covers a first start on the 16 GB machine with images already pulled.
