# Reliability Requirements — u1-walking-skeleton

There is no availability target for a local demo, so no SLA applies. Reliability here means the data stays correct across stops, failures and restarts (NFR4). The kill-and-resume proof under load is U6's; the skeleton puts the mechanisms in place.

| ID | Requirement | Pass / fail criterion | Source |
|---|---|---|---|
| NFR4.1 | The job saves its state regularly, with exactly-once commits. | The job saves its state every 10 seconds (the commit interval, NFR1.1) to MinIO. Lakehouse commits happen only together with a saved state, so a commit is never applied twice. | NFR4, rules.md BR4.3 |
| NFR4.2 | Changes can be re-read after a stop or a fresh start. | Topics are kept for at least 7 days (`CDC_TOPIC_RETENTION`, default 7 days). | NFR4, rules.md BR6.4 |
| NFR4.3 | Infrastructure failures are retried a bounded number of times. | The job restarts from saved state up to 3 times, 10 seconds apart, then stops with the error logged (BR6.5). | NFR4, contract C7 failure policy |
| NFR4.4 | Re-reading changes never duplicates rows. | After a restart from saved state, or a fresh start, the smoke check passes and the starter table holds each key once. Writes are by key (BR3.8). | NFR4, rules.md BR3.8 |
| NFR4.5 | Restart works from any job state. | `cdc-control restart` succeeds when the job is running, stopped, failed or never started (BR6.4). There is one end-to-end test per state. | NFR4, rules.md BR6.4 |

## Accepted limits

- **One Kafka broker with no replication.** Losing the broker's volume loses unread changes. This is accepted because the data is synthetic and can be recreated (team.md, Deployment: rollback recreates volumes).
- **Saved state and data files share one MinIO.** Losing that volume means starting fresh, which is also accepted for the same reason.

## Backup and recovery

There are no backups. Recovery means recreating the containers and volumes, then running `cdc-control start` (team.md, Deployment).

## Sources

- `inception/requirements-analysis/requirements.md` (NFR4)
- `inception/contract-design/contract-summary.md` (C3 failure behaviour)
- `construction/u1-walking-skeleton/functional-design/rules.md` (BR3.8, BR4.3, BR6.4, BR6.5)
- `aidlc/spaces/default/memory/team.md` (Deployment)
- `construction/u1-walking-skeleton/nfr-requirements/nfr-requirements-questions.md` (confirmed summary)

## Assumptions & Open Questions

- [assumption] The exactly-once commit behaviour of the Iceberg sink is confirmed against the pinned versions in Code Generation.
