## Review

**Verdict:** READY
**Reviewer:** aidlc-architecture-reviewer-agent
**Date:** 2026-12-07T01:29:21Z
**Iteration:** 1
**Verdict Dictated:** no

### Findings

| ID | Severity | Location | Finding | Required action | Status |
|---|---|---|---|---|---|
| R-01 | Major | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/inception/contract-design/contract-summary.md > C5 (identifier_fields, partitioning) and C1 (options.partitioning, example) | C5 sets the Iceberg row key to the source primary key and allows any column as a partition column. The C1 example and the C6 starter table partition `orders` by `created_at` (day) while the key is `order_id`. The Flink Iceberg upsert sink, as I recall its documentation, requires every partition column to be among the key (equality) columns, so this combination is likely to be rejected or to leave stale rows when a partition value changes. I did not check this against the pinned Iceberg and Flink versions. | Add a rule to C1 and C5 that partition columns must be part of the primary key, or say how a partition column outside the key is handled. Refuse such an entry at registration (U2). Change the C1 example and confirm the walking skeleton works with partitioning. | New |
| R-02 | Major | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/inception/contract-design/contract-summary.md > C6 rules (replication settings) and C3 envelope (`before`) | C6 says the generator's setup applies the replication settings the capture tool needs, but the generator is U4 and the walking skeleton (U1) ships its own `orders` table. Nothing says who sets the replica identity on `orders` or which setting is required. C3 promises `before` on updates, and delete handling needs the old key and values. PostgreSQL only provides these under a suitable replica identity. | Name the required source settings (publication, replica identity, slot) in C6. Give ownership of applying them to the control tool or CaptureController (U1), not only to the generator. Say what `before` holds for updates and deletes under that setting. | New |
| R-03 | Minor | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/inception/contract-design/contract-summary.md > C5 `_cdc_written_ts` and "Rules" | C5 defines `_cdc_written_ts` as the commit time, but it is a column value stamped before the Iceberg commit. Flink commits on checkpoints, so the stamp is earlier than the real visibility time and freshness is understated by up to one checkpoint interval. | State that the stamp is the time of writing, or require the checker to add the checkpoint interval. Choose one definition for the US4.5 freshness rule. | New |
| R-04 | Minor | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/inception/contract-design/contract-summary.md > C2 provider U2 versus C7 `restart` (U1) | The registration records (C2) are built in U2, but U1's restart is what picks up a new entry. How U1 tells new from unchanged entries without C2 is not stated. | State the U1 behaviour when C2 does not exist yet, for example capture every valid entry on each restart. Alternatively move the minimal C2 table to U1. | New |
| R-05 | Minor | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/inception/contract-design/contract-summary.md > C3 `source.ts_ms` and C5 `_cdc_source_ts` (not_null) | Initial-copy rows (`op: r`) carry the snapshot time, not a commit time. The two change-time columns are then misleading for those rows, and freshness samples must exclude them. | Say what `_cdc_source_ts` holds for `op: r` rows. Require the checker's freshness sample to ignore them. | New |
| R-06 | Minor | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/inception/contract-design/contract-summary.md > C7 exit codes and Open questions table | Exit codes are undefined when `start` finishes with some entries refused (others proceed) and when the smoke check fails. Two open points (C7 how paths and service names are passed, which blocks U1; C3 in-flight detection, which blocks U5) are small enough to settle in this stage. | Assign exit codes for these cases. Fix the C7 configuration mechanism (for example, environment variable names with defaults). Settle the in-flight rule now: lag at zero for every topic, plus the generator stopped. | New |
| R-07 | Minor | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/inception/contract-design/contract-summary.md > C1 schema (`source`, `target`, bucket rule) and C4 type_mapping | `source` and `target` allow unknown keys while the entry level forbids them. "buckets required when transform = bucket" appears only as a comment, not as a schema rule. Types outside the listed mapping (real, double, uuid, json) have no stated outcome. | Set `additionalProperties: false` on the nested objects. Express the bucket rule as a conditional. State that any type not in the mapping makes the table refused as unsupported (US1.4). | New |

### Validation Tool Results

| Tool | Result | Interpretation |
|---|---|---|
| none listed in stage frontmatter | n/a | Review done by reading the artifacts and cross-checking contracts against components.md and unit-of-work.md. |

### Summary

The seven contracts cover every component boundary and their owners match the unit list. Two Major gaps could break the walking skeleton: partition columns that are not part of the Iceberg row key, and no named owner for the source replication settings. Both are cheap to fix at the contract level now. The Minor items are clarifications.
