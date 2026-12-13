# Performance Requirements — u1-walking-skeleton

The skeleton proves that the pieces connect. It does not prove the load targets: those (NFR1 freshness and NFR3 throughput at 1,000 changes per second) are measured in U6. The skeleton fixes the settings those targets depend on and meets its own time limits.

| ID | Requirement | Pass / fail criterion | Source |
|---|---|---|---|
| NFR1.1 | Written rows become visible on a fixed, short cycle. | The job commits to the lakehouse every 10 seconds, so any written row is visible within 10 seconds of `_cdc_written_ts`. The setting is `CDC_COMMIT_INTERVAL`, default 10 s. | NFR1, rules.md BR4.3 |
| NFR1.2 | The smoke check is quick. | Each smoke-check phase (insert seen, delete seen) completes within 2 minutes on the 16 GB machine. Otherwise the check fails (BR6.2). | NFR1, rules.md BR6.2 |
| NFR1.3 | The freshness budget is set aside for U6 to verify. | The NFR1 rule (at least 95% within 60 s, none over 2 min, at 1,000 changes per second) is measured in U6 with the generator. U1 records only that the 10-second commit interval uses at most 10 s of the 60 s budget. | NFR1 |
| NFR2.1 | A table added by restart is copied quickly. | After `cdc-control restart` with a new 10,000-row table and no load, the copy has finished and the table's row count matches the source within 2 minutes of the command returning. | NFR2 (as relaxed by ADR-001), US2.1 AC2.1.1 |

## Benchmarks

- The smoke check runs as part of the Construction Verification Command (`bash scripts/verify.sh`) and records each phase's elapsed time in its output.
- NFR2.1 is checked by one end-to-end test that seeds 10,000 synthetic rows.

## Sources

- `inception/requirements-analysis/requirements.md` (NFR1, NFR2)
- `construction/u1-walking-skeleton/functional-design/rules.md` (BR4.3, BR6.2), `functional-spec.md` (WF3, WF5)
- `construction/u1-walking-skeleton/nfr-requirements/nfr-requirements-questions.md` (confirmed summary)

## Assumptions & Open Questions

- [assumption] Images are already pulled when the time limits are measured. The first download is not timed.
