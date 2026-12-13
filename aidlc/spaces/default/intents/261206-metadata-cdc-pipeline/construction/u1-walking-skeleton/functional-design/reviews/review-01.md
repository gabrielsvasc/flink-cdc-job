## Review

**Verdict:** NOT-READY
**Reviewer:** aidlc-architecture-reviewer-agent
**Date:** 2026-12-07T12:59:16Z
**Iteration:** 1
**Verdict Dictated:** no

### Findings

| ID | Severity | Location | Finding | Required action | Status |
|---|---|---|---|---|---|
| R-01 | Major | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/construction/u1-walking-skeleton/functional-design/rules.md > BR4.2 and BR4.3 (against contract-summary.md C5) | C5 defines `_cdc_written_ts` as the time the change was committed to the table, and says freshness is `_cdc_written_ts` minus `_cdc_source_ts`. BR4.2 stamps the job's write time instead, and BR4.3 says the row becomes visible up to 10 s later and that U5 "adds this interval". The two meanings differ by up to the commit interval, so U5 and U6 freshness results depend on which one the code implements. A writer also cannot know the commit time when it stamps a row, so the C5 wording cannot be built as written. | Pick one meaning for `_cdc_written_ts`. Either change C5, which U1 owns, to "job write time" and define the freshness formula to match, or change BR4.2 to a mechanism that really yields commit time. Record the change in the contract in the same commit. | New |
| R-02 | Major | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/construction/u1-walking-skeleton/functional-design/functional-spec.md > WF1 step 6, WF2 step 4, WF3, state machine "Ready --> Refused" (against rules.md BR1.4, BR4.4, BR6.3) | BR1.4 and BR4.4 refusals happen inside the Flink job at submit time, but exit code 2 ("some entries refused") is produced by `cdc-control`. The spec does not say how the job's refusals get back to the command. The control tool has no way to know them, and WF1 step 7 would run the smoke check on an entry that was just refused. The state machine also treats these as a "Ready to Refused" transition after capture and copy have already been done for that table. | Define the channel by which job-side refusals reach the control tool (for example, validation in the control tool using the registry schema before submit, or a job report read back), the resulting exit code, and what the smoke check does when its table is refused. Add a rejected state to the entry diagram for the BR2.2 case, which currently ends in exit code 2 but has no state. | New |
| R-03 | Major | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/construction/u1-walking-skeleton/functional-design/functional-spec.md > Job state machine "Failed --> [*]" and WF2 step 2 (against rules.md BR6.4, BR6.5) | After 3 failed attempts the job is Failed with no exit path, and the restart command requires a successful "stop with saved state" or it exits 4 with nothing changed (BR6.4). A job that has already failed cannot be stopped with a savepoint, so the operator has no defined way to recover or to onboard a new table. The expected path (start from the last checkpoint) is not specified. Restart on a job that was never started or is already stopped is also undefined. | Specify restart behaviour for each job state (Running, Stopped, Failed, absent): what state it resumes from and the exit code. Add a recovery transition out of Failed. | New |
| R-04 | Major | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/construction/u1-walking-skeleton/functional-design/traceability.json > AC4.2.1 maps only to BR5.1 | AC4.2.1 requires a documented query that shows a replicated table's rows with every source column, and the team's skeleton proof is "shows the result in the Iceberg table". No workflow, rule or entity in the spec defines this query surface (engine, command or documented statement). BR5.1 only creates the table, so the OK status is not backed by any design. | Add a workflow or rule for the documented query (how the viewer reads the Iceberg table, and which command or document delivers it). Map AC4.2.1 to it. | New |
| R-05 | Minor | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/construction/u1-walking-skeleton/functional-design/functional-spec.md > Integration points C1, Assumptions | The spec changes the C1 example to `bucket` on `order_id` and adds BR1.4 (partition columns must be key columns), but `contract-summary.md` C1 still shows `day` on `created_at`, and C1's schema does not state the key-column rule. A consumer reading the contract sees an example that BR1.4 refuses. | Update C1 in the contract, including the rule and the example, as part of this unit, rather than leaving it as an assumption. | New |

### Validation Tool Results

| Tool | Result | Interpretation |
|---|---|---|
| (none listed in stage frontmatter) | not run | Cross-references checked by hand: every BR ID cited in traceability.json exists in rules.md. AC4.2.1 is mapped to BR5.1 without design behind it (see findings). |

### Summary

The model is mostly coherent and the BR cross-references resolve, but four Major gaps remain: the `_cdc_written_ts` meaning contradicts C5, job-side refusals have no path back to the command's exit code, the restart command has no recovery from a Failed job, and the documented query behind AC4.2.1 is not designed. A developer would have to guess on each.
