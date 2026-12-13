## Review

**Verdict:** READY
**Reviewer:** aidlc-architecture-reviewer-agent
**Date:** 2026-12-08T10:26:07Z
**Iteration:** 1
**Verdict Dictated:** no

### Findings

| ID | Severity | Location | Finding | Required action | Status |
|---|---|---|---|---|---|
| R-01 | Major | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/construction/u1-walking-skeleton/nfr-requirements/security-requirements.md > NFR6.3 | The capture user is limited to replication rights and read access to captured tables only. But the design copies existing rows through Debezium's incremental snapshot, which uses a signal table in the source database (tech-stack-decisions.md; rules.md line 69 adds tables to the capture publication). That needs write access to the signal table and rights over the publication. The setup user is the only one stated to write, and only for the starter table and the marker row. As written, the least-privilege rule and the chosen capture mechanism contradict each other, and Code Generation would have to guess. | State which user owns the signal table, publication and its writes. Either give the capture user insert on the signal table only and publication rights, or make the setup user perform them. Update the pass/fail criterion to match. | New |
| R-02 | Minor | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/construction/u1-walking-skeleton/nfr-requirements/reliability-requirements.md > NFR4.3 | The Source column cites "contract C7 failure policy". The 3 attempts, 10 seconds apart policy is in C3's failure behaviour (contract-summary.md line 179). C7 only defines exit codes. The Sources list of the same file correctly names C3, so the table and list disagree. | Cite C3 failure behaviour in the NFR4.3 Source cell. | New |
| R-03 | Minor | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/construction/u1-walking-skeleton/nfr-requirements/performance-requirements.md > NFR2.1 | NFR2 requires the first change to be visible within 2 minutes of the metadata entry being saved, restart included. NFR2.1 starts the clock when the restart command returns, which excludes the restart. It also tests row-count match rather than the first change, and the "relaxed by ADR-001" basis is cited but not restated. The skeleton check could pass while NFR2 as written fails. | Say that the 2-minute window starts when the command returns, and restate in one line what ADR-001 relaxed. Alternatively, time from entry save. | New |
| R-04 | Minor | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/construction/u1-walking-skeleton/nfr-requirements/security-requirements.md > NFR6.6 | "No anchors expanding beyond a size limit" gives no number, so the criterion cannot be tested. | Give the limit, for example a maximum file size and alias expansion count, as a setting with a default. | New |
| R-05 | Minor | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/construction/u1-walking-skeleton/nfr-requirements/tech-stack-decisions.md > Runtime stack | The versions of Flink, Kafka, PostgreSQL and the connectors are not fixed. The Flink Iceberg connector support for Flink 1.20 upsert and Debezium's incremental snapshot are left as assumptions because the docs service was down. Several NFRs (NFR4.1 exactly-once, NFR1.1) depend on them. | Confirm the compatibility assumptions early in Code Generation and record the pinned versions. Treat a failed assumption as a return to this stage. | New |

### Validation Tool Results

| Tool | Result | Interpretation |
|---|---|---|
| none listed in the stage definition | not run | Checked traceability.json by hand: NFR1 to NFR9 all map to existing requirement IDs. Container memory limits sum to 10 GB, as claimed. |

### Summary

Coverage of NFR1 to NFR9 is complete and the criteria are mostly measurable. The main gap is the least-privilege user model, which does not allow for the signal table and publication that the chosen snapshot mechanism needs. That is one Major and four Minor findings, which is not blocking.
