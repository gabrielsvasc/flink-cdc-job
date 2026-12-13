# Scalability Design — u1-walking-skeleton

Everything runs on one machine, so scale means vertical sizing inside a fixed memory budget. There is no auto-scaling or load balancing.

| Target | Design |
|---|---|
| NFR3.1 parallelism | `CDC_JOB_PARALLELISM` (default 2) is passed when the job is submitted. The task manager offers 2 slots. Raising it beyond 2 means raising the slot count and memory, which is U6's tuning. |
| NFR5.1 memory limits | Every service in the Compose file sets `mem_limit`. The split is PostgreSQL 1 GB, Kafka 1.5 GB, Kafka Connect 1.5 GB, Schema Registry 0.5 GB, Flink job manager 1 GB, task manager 3 GB, REST catalog 0.5 GB, MinIO 1 GB: 10 GB in total. A build check sums the limits and fails over 12 GB or on a service with none. Each JVM's heap is set below its container limit, at about 60–70%. |
| NFR5.2 no out-of-memory | Inside the task manager's 3 GB, Flink's managed memory holds the on-disk state store's working memory (Q2), so the store cannot grow past its share. After the verification command, the script reads each container's out-of-memory flag and restart count and fails if either is set. |

## Data partitioning

- Each topic has 1 partition in the skeleton. Changes to one key stay in order because the topic key is the primary key (C3).
- The Iceberg table is partitioned only by primary-key columns, which BR3.x and C5 require.

## Sources

- `construction/u1-walking-skeleton/nfr-requirements/scalability-requirements.md`
- `inception/contract-design/contract-summary.md` (C3, C5)
- `construction/u1-walking-skeleton/nfr-design/nfr-design-questions.md` [Q2] and the confirmed summary

## Assumptions & Open Questions

- [assumption] The JVM heap fractions are starting values, adjusted in Code Generation if a component does not start inside its limit.
