# Practices Discovery — Questions

Context: this repository has no build, CI, formatter or source files yet, so every suggestion below is a default adapted to this project (one developer, Java, local Docker only, zero budget, default branch `master`). The draft is in `team-practices.md`. The order of the no-restart experiment versus the rest of the work is already settled (experiment first, scope-document.md) and is not asked again.

## Q1. [Developer] How should work land on the main line of the repository?

Context: this repository's main line is `master` (not `main`). Suggested: short-lived branches, each squash-merged into `master` as one commit.

A. Short-lived branches, squash-merged into `master` (one commit per piece of work)
B. Short-lived branches, merged into `master` with a merge commit (every step kept)
C. Commit straight to `master`, no branches
D. Not yet defined
X. Other (please specify)

[Answer]: A

## Q2. [Developer] Build a thin end-to-end slice first? A walking skeleton is a minimal version that runs the whole way through, built first to prove the pieces connect before the real features go in.

Context: suggested slice is one PostgreSQL table reaching its lakehouse table with inserts, updates and deletes, proven by one local command.

A. Yes — one table end to end first, proven by a single local command
B. No — build the pieces in order and connect them later
X. Other (please specify)

[Answer]: A

## Q3. [Quality engineer] When are tests written?

A. After the code — implement each layer, then write and run its tests (test-after)
B. Before the code — write a failing test first, then make it pass (TDD)
C. A mix — end-to-end checks written first, unit tests after the code
D. Not yet defined
X. Other (please specify)

[Answer]: C

## Q4. [Quality engineer] Where must the tests pass before a change lands on `master`?

Context: the `mvp` plan requires tests to run in CI before merge; no CI exists yet.

A. GitHub Actions (free) on every pull request / push
B. A documented local command run before merging, no hosted CI
C. Both — the local command, and GitHub Actions as the check of record
D. Not yet defined
X. Other (please specify)

[Answer]: A

## Q5. [Quality engineer] What counts toward the 80% line-coverage floor?

Context: the `mvp` plan sets an 80% line-coverage floor; the question is only what code it is measured on.

A. All our Java code except generated code and job start-up / wiring code
B. All our Java code, no exclusions
C. Not yet defined
X. Other (please specify)

[Answer]: A

## Q6. [Developer] Which build tool?

A. Maven
B. Gradle
C. No preference — choose what fits best
X. Other (please specify)

[Answer]: A

## Q7. [Release engineer] How is the demo "deployed"?

Context: there is no staging or production; suggested is one local Docker Compose environment started by hand.

A. By hand: one documented command builds from `master`, starts the local stack and runs a smoke check; git tags (e.g. v0.1.0) mark milestones
B. Same, without tags
C. Automatically: the local stack restarts whenever `master` changes
D. Not yet defined
X. Other (please specify)

[Answer]: A

## Q8. [Developer] How is code style enforced?

A. Automatic formatter in the build, plus a static checker (e.g. Checkstyle) that blocks the merge on failure
B. Automatic formatter in the build only; static checker deferred
C. No enforced style for the first version
D. Not yet defined
X. Other (please specify)

[Answer]: A

## Q9. [Product owner] Which hard rules should always hold for this project? (select all that apply)

Context: these become ALWAYS / NEVER rules every later stage must follow.

A. NEVER load real or personal data — synthetic data only
B. NEVER commit credentials or secrets to the repository
C. ALWAYS pin the versions of PostgreSQL, Kafka, Flink, Iceberg and their connectors
D. None
X. Other (please specify)

[Answer]: A, B, C

## Consolidated Summary Confirmation

- Way of working: short-lived branches, squash-merged into `master` (one commit per piece of work); integration branch `master` (Q1)
- Walking skeleton: yes — one table end to end first, proven by a single local command (Q2)
- Testing: a mix — end-to-end checks written first, unit tests after the code (Q3)
- CI: tests must pass in GitHub Actions before a change lands on `master` (Q4)
- Coverage: the 80% floor is measured on all our Java code except generated code and job start-up / wiring code (Q5)
- Build tool: Maven (Q6)
- Deployment: by hand — one documented command builds from `master`, starts the local stack and runs a smoke check; git tags mark milestones (Q7)
- Code style: automatic formatter in the build plus a static checker that blocks the merge on failure (Q8)
- Hard rules: NEVER load real or personal data; NEVER commit credentials or secrets; ALWAYS pin the versions of PostgreSQL, Kafka, Flink, Iceberg and their connectors (Q9)

Does this all look correct before I generate the artifact?

- Looks correct
- Request changes

[Answer]: Looks correct
