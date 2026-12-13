# Scalability Requirements — u1-walking-skeleton

Scale here means fitting the target load onto one 16 GB machine, not growing across machines. The skeleton fixes the memory budget and the job's parallelism setting. U3 (10 tables) and U6 (load proof) exercise them.

| ID | Requirement | Pass / fail criterion | Source |
|---|---|---|---|
| NFR3.1 | The job's parallelism is a setting. | `CDC_JOB_PARALLELISM` (default 2) sets the job's parallelism without a code change. The throughput target (NFR3) is proven in U6. | NFR3 |
| NFR5.1 | Every container has a fixed memory limit within a 12 GB total. | The stack definition sets a limit on every container. The limits add up to at most 12 GB. The starting split is PostgreSQL 1 GB, Kafka 1.5 GB, Kafka Connect 1.5 GB, Schema Registry 0.5 GB, Flink job manager 1 GB, Flink task manager 3 GB, REST catalog 0.5 GB and MinIO 1 GB, which totals 10 GB. A build check fails if a container has no limit or the total exceeds 12 GB. | NFR5 |
| NFR5.2 | Nothing runs out of memory during the skeleton's checks. | During the Construction Verification Command, no container is restarted or killed for lack of memory (checked from the container runtime's status after the run). | NFR5 |

## Capacity notes

| Item | Skeleton | Later |
|---|---|---|
| Tables | 1 starter table, plus any added by restart | 10 tables (U3) |
| Load | Smoke rows only | 1,000 changes per second (U4, U6) |
| Kafka partitions per topic | 1 | Revisited in U3 with the parallelism setting |

## Sources

- `inception/requirements-analysis/requirements.md` (NFR3, NFR5)
- `construction/u1-walking-skeleton/nfr-requirements/nfr-requirements-questions.md` [Q4] and the confirmed summary

## Assumptions & Open Questions

- [assumption] The 2 GB left inside the 12 GB budget is spare for tuning in U6. The 4 GB outside it is for the operating system and the generator.
