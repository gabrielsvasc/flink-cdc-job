## Review

**Verdict:** READY
**Reviewer:** aidlc-product-lead-agent
**Date:** 2026-12-07T00:07:21Z
**Iteration:** 1
**Verdict Dictated:** no

### Findings

| ID | Severity | Location | Finding | Required action | Status |
|---|---|---|---|---|---|
| R-01 | Major | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/inception/user-stories/stories.md > US1.1 AC1.1.1, US1.7, US1.8, Story map | US1.1 is a Must story, but AC1.1.1 starts from "the pipeline is running" and requires a new table to replicate with no redeploy. Both ways of delivering that on a running pipeline (US1.7 live pick-up, US1.8 restart) are only Should. An MVP with neither would still fail a Must criterion, and the story does not say how an entry is picked up in that case. | State in AC1.1.1 whether it is checked with the entry present at pipeline start, or tie it to whichever of US1.7 or US1.8 the experiment selects. Say which path counts for the MVP line. | New |
| R-02 | Major | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/inception/user-stories/stories.md > US2.1 AC2.1.1-2.1.2, US1.2 AC1.2.4, Dependencies diagram | Early stories (US2.1, US1.2, US1.3 and others) use the comparison check as their pass condition. That check is built in US4.3/US4.4, which depend on US3.5, which depends on US3.1, which depends on US2.1. The dependency graph is circular for these criteria. The team's practice is to write the end-to-end check first, but no story delivers the check before the walking skeleton. | Add a dependency or a skeleton-level story for a minimal comparison check delivered with US5.1/US1.1. Alternatively, give the early stories their own simple oracle, such as a row count or a key lookup, and keep the full check for US4.3. | New |
| R-03 | Minor | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/inception/user-stories/stories.md > US4.3 AC4.3.4 | The check must "refuse to run" while changes are in flight, but nothing says how in-flight is detected, for example consumer lag at zero or the generator stopped. QA cannot write a deterministic test for it. FR7.5 only says the check runs when nothing is in flight. | Define the in-flight signal, or reword the criterion to a testable condition. | New |
| R-04 | Minor | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/inception/user-stories/stories.md > US5.5 AC5.5.1-5.5.3 vs US5.1 AC5.1.4 | US5.5 bundles formatting, static checks, coverage, secrets and version pinning, which is more than one behaviour. AC5.5.3 duplicates AC5.1.4 on pinned versions. AC5.5.2 ("when I search it") has no defined method. | Split the story or narrow it. Drop the duplicate pinning criterion. Name how the no-secrets check is run, for example a secret scan in CI. | New |
| R-05 | Minor | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/inception/user-stories/stories.md > US3.6 (traces to FR1.3, FR1.5, NFR9) | A dropped source table is not covered by any of the cited requirements. FR1.3 covers entries, and FR1.5 covers removal. The behaviour was settled in Q3 but has no requirement behind it. | Trace US3.6 to a requirement added with its Q3 origin, or note the Q3 origin in the story's Requirements line. | New |
| R-06 | Minor | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/inception/user-stories/stories.md > US1.7 AC1.7.3 | AC1.7.3 is a status rule ("marked not delivered"), not a testable behaviour. | Move it to the story notes or the Priority line. | New |
| R-07 | Minor | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/inception/user-stories/stories.md > US1.2, US3.4 | Two corners are left silent. One is two entries naming the same source table (only a shared target is refused). The other is a `numeric` column with no declared precision (AC3.4.4 covers only `numeric(12,4)`). | Add a criterion for each, or record them as an assumption or out of scope. | New |

### Summary

The stories are well-formed, trace to FR1-FR9 and NFR1-NFR9, and use Given/When/Then with mostly observable outcomes; the corners that were settled in Q3 are flagged with ⚑. Two Major gaps are workable: the Must/Should tension in US1.1, and the comparison check being used as an oracle before any story delivers it. Neither blocks engineering if the human settles them at the gate.
