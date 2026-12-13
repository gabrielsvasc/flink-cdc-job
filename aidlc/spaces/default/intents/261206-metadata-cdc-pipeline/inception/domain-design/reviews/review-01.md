## Review

**Verdict:** NOT-READY
**Reviewer:** aidlc-architecture-reviewer-agent
**Date:** 2026-12-07T00:47:51Z
**Iteration:** 1
**Verdict Dictated:** no

### Findings

| ID | Severity | Location | Finding | Required action | Status |
|---|---|---|---|---|---|
| R-01 | Major | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/inception/domain-design/decisions.md > ADR-001 Consequences; components.md > Assumptions & Open Questions | ADR-001 drops US1.7 (live onboarding) and US1.8 (automatic restart) and redefines NFR2 ("within 2 minutes of the metadata entry being saved") to be measured from the restart command. The upstream requirements make the onboarding experiment the decider (FR3.2 and requirements.md say the experiment runs first and picks FR3.1 or FR3.2). The experiment was never run, so a requirement is relaxed by a design decision with no evidence. A manual restart also means an entry saved but not yet restarted is never replicated, which is not what NFR2 states. | Get the human's explicit decision at the gate: either record the NFR2 relaxation as an accepted change to the requirements (and update FR3.2 and the stories), or keep US1.8 (automatic restart) in scope. Also say whether the experiment is skipped on purpose. | New |
| R-02 | Major | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/inception/domain-design/components.md > ChangeRouter, LakehouseWriter, TableSchemaSnapshot, LakehouseTableSpec | Nothing supplies the source table's columns and types to the Flink job. CaptureController reads column definitions from PostgreSQL but passes them to no one. LakehouseWriter "creates the table with every source column and the primary key" and ChangeRouter compares events with "the table's known columns", yet neither depends on PostgreSQL, CaptureController or any other owner of that schema. A developer cannot tell where TableSchemaSnapshot.columns and LakehouseTableSpec.columnsKeyColumns come from. | Name the owner and the flow of the source schema (for example CaptureController records it in the registration record, or the writer derives it from the first event or a schema registry), and add the matching depends_on edge. | New |
| R-03 | Major | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/inception/domain-design/components.md > MetadataCatalog (RegistrationRecord.status), LakehouseWriter (empties table on re-registration), CaptureController (requests copy) | Re-registration spans three components with no owner for the status transition. LakehouseWriter reads "re-registration status" to empty the table, but nothing says who moves a record from "re-registered" back to "registered" after the table is emptied. Without it, every restart empties the table again. The ordering of "empty, then initial copy lands" between the writer and the capture request is also unspecified, and a crash between the two steps leaves an undefined state. US5.2 requires no loss or repetition. | Define the RegistrationRecord state machine (states, who sets each transition, when) and the order and crash-recovery of empty versus copy for a re-registered table. | New |
| R-04 | Minor | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/inception/domain-design/decisions.md > ADR-005 | ADR-005 is Status: Proposed and is an [assumption] (control schema in PostgreSQL), but MetadataCatalog, ChangeRouter and LakehouseWriter all depend on it. The Flink job would read PostgreSQL at runtime, which is not listed under ChangeRouter or LakehouseWriter external dependencies. | Confirm or reject ADR-005 at the gate; list the control schema as an external dependency of the job components, or state that the job gets a snapshot at start. | New |
| R-05 | Minor | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/inception/domain-design/components.md > ConsistencyChecker, OperationsCommands | The smoke check's single-key comparison is described as a dependent interaction but is not among ConsistencyChecker's responsibilities. The checksum must exclude the two change-time columns by name, a coupling to LakehouseWriter's naming with no shared owner, which weakens the "independent of pipeline code" claim. | Add the single-key comparison to ConsistencyChecker's responsibilities; record who owns the change-time column names (catalog or a shared constant). | New |
| R-06 | Minor | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/inception/domain-design/components.md > Assumptions & Open Questions | The team's Walking Skeleton practice still says the experiment runs first; the document only notes it "can be updated". US5.5 and US5.7 are N/A in traceability, which is reasonable. | Carry the practice update as an explicit follow-up once the human decides on the first finding. | New |

### Validation Tool Results

| Tool | Result | Interpretation |
|---|---|---|
| none listed for this stage | not run | Dependency graph checked by hand: no cycles (ChangeRouter to LakehouseWriter to MetadataCatalog is one-directional); all entity references resolve to TableEntry in MetadataCatalog; traceability covers US1.1 to US5.7 with the stated N/A items. |

### Summary

The component split is clean and acyclic, but three gaps would force a developer to guess: the NFR2 relaxation made without the planned experiment, the missing source-schema flow into the Flink job, and the unowned re-registration state transition. Weigh the first as a requirements decision before approving.
