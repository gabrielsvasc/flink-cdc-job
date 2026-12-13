# Practices Discovery — Evidence

Greenfield first run. Written by `aidlc-pipeline-deploy-agent` working alone
(collaborators off: no support-agent reviews and no contribution files). The
lead draft was built from the `org.md` defaults adapted to this project; the
practices interview (`practices-discovery-questions.md`, Q1–Q9, consolidated
summary confirmed "Looks correct") settled every point.

## Participants

| Participant | Role in this run |
|-------------|------------------|
| `aidlc-pipeline-deploy-agent` (lead) | Inspected the sources below, wrote the draft, integrated the interview answers. |
| The person (sole developer) | Answered Q1–Q9 and confirmed the consolidated summary. |
| Support agents (quality, developer, devsecops) | Not dispatched: collaborators off for this run. |

## What was inspected

| Source | What it showed |
|--------|----------------|
| `aidlc/spaces/default/memory/org.md` — `## Way of Working` | Framework default: trunk-based, squash-merge, base and target `main`, integration branch `main`. Used as a suggestion only. |
| `org.md` — `## Walking Skeleton` | Skeleton applies when the scope declares `skeleton: on`; verified by a human-authorised Construction Verification Command, then a skeleton checkpoint. |
| `org.md` — `## Testing Posture` | Default Methodology `test-after`; `mvp` adds an 80% line-coverage floor and CI execution before merge. |
| `org.md` — `## Deployment` | Deploy on merge to staging; manual approval for production. |
| `org.md` — `## Code Style` | Defer to project formatter/linter config; language-idiomatic naming. |
| `aidlc/spaces/default/memory/team.md`, `project.md` | Empty templates: this is a first run, no affirmed baseline. |
| `.claude/scopes/aidlc-mvp.md` | `skeleton: on`. |
| `git log --all`, `git branch -a`, `git remote -v` | One commit `a2af524` ("Init project") on `master`, `origin/master` and `feature/backend-app` (HEAD). Local branches: `master`, `feature/backend-app`. Remote: `origin` on GitHub. No `main` branch exists. |
| `git ls-files` | Only AI-DLC framework files (`.claude/`, `aidlc/`, `.gitignore`, `.mcp.json`, `aidlc.settings.json`). No application source. |
| Search for build/CI/style config | None found: no `.github/`, `pom.xml`, `build.gradle*`, Maven/Gradle wrappers, `.editorconfig`, Checkstyle/Spotless config, `.pre-commit-config.yaml`, `docker-compose*`, `Dockerfile*`, or `src/`. |
| `ideation/intent-capture/intent-statement.md` | Learning/portfolio project; local or demo only; no cloud production. |
| `ideation/feasibility/constraint-register.md` | Java (C-T3); one machine, 16 GB, Docker (C-T4); solo (C-O1); few weeks part-time (C-O2); zero budget (C-O3); synthetic data only (C-R1). |
| `ideation/scope-definition/scope-document.md` | Risk-first sequencing: step 1 experiment (new table without restart), step 2 one table end to end, step 3 4–10 tables (completes MVP); comparison check and manual freshness measurement are Must. |

## What was inferred

- **Integration branch is `master`, not `main`.** The framework default names
  `main`, which does not exist in this repository; `master` is the default and
  only remote branch. Construction worktrees would fail against `main`.
- **The repository already uses feature branches** (`feature/backend-app` is
  checked out with no commits of its own yet). That fits trunk-based or GitHub
  Flow with short-lived branches; it is not evidence of GitFlow.
- **No second reviewer exists** (C-O1), so PR-based peer review is not a
  practice to assume; review is self-review plus workflow gates.
- **No staging or production environment** (intent-statement, scope out-of-
  scope list), so "deploy on merge to staging" and a production approval gate
  do not apply; deployment reduces to starting the local Docker stack and
  running a smoke check.
- **Walking skeleton fits naturally**: `mvp` has `skeleton: on`, and the scope's
  step 2 (one table end to end) is already a thin end-to-end slice.
- **Testing posture has no local evidence**; the framework default
  (test-after, 80% line coverage, CI before merge) is the only source. The
  80% floor and CI-before-merge are scope-added for `mvp`, so they are carried
  in the draft; the interview decides how CI is provided (none exists).
- **Code style has no local evidence**; Java needs an explicit formatter choice
  because the org.md list names none for Java.

## Interview decisions

| Q | Area | Decision | Where it lands |
|---|------|----------|----------------|
| Q1 | Way of Working | Short-lived branches, squash-merged into `master`, one commit per piece of work; integration branch `master` | team-practices.md `## Way of Working` |
| Q2 | Walking Skeleton | Yes: one table end to end first (inserts, updates, deletes), proven by one local command. Order versus the no-restart experiment was already settled in scope-document.md (experiment first) and was not asked again | `## Walking Skeleton` |
| Q3 | Testing Posture | A mix: end-to-end checks written first, unit tests after the code, so Methodology `custom` | `## Testing Posture` |
| Q4 | Testing Posture | Tests must pass in GitHub Actions before a change lands on `master` | `## Testing Posture`, `## Way of Working` |
| Q5 | Testing Posture | 80% line-coverage floor on all our Java code except generated code and job start-up / wiring code | `## Testing Posture` |
| Q6 | Testing Posture / Code Style | Build tool: Maven | `## Testing Posture`, `## Code Style` |
| Q7 | Deployment | By hand: one documented command builds from `master`, starts the local Docker Compose stack, runs a smoke check; git tags (e.g. `v0.1.0`) mark milestones; rollback to the previous tag | `## Deployment` |
| Q8 | Code Style | Automatic Java formatter in the build plus a static checker (e.g. Checkstyle) that blocks the merge on failure | `## Code Style` |
| Q9 | Hard rules | ALWAYS pin versions of PostgreSQL, Kafka, Flink, Iceberg and connectors; NEVER load real or personal data; NEVER commit credentials or secrets | discovered-rules.md |

Consolidated summary: confirmed "Looks correct".

## Changes from the lead draft

- Methodology changed from the draft's `test-after` to `custom` (Q3).
- The open points on branch name, squash, skeleton, CI provider, coverage
  exclusions, build tool, deployment, and style enforcement were all settled as
  listed above; the draft's "optional" wording for tags and the static checker
  was replaced by the affirmed answers.
- discovered-rules.md moved from `None.` to the three human-stated rules (Q9).

## Remaining uncertainty

- **Specific tools not chosen in the interview**: the exact Java formatter
  (and its style), the static checker (Checkstyle was an example), and the test
  and coverage libraries. These are implementation choices for Construction;
  they must be free and run inside the Maven build.
- **Coverage on runtime glue**: whether the Flink job's non-wiring code reaches
  80% line coverage from unit tests alone; checked at Build and Test. The floor
  may not be weakened to make it pass.
- **End-to-end checks in GitHub Actions**: whether the full Docker stack fits a
  hosted CI runner. If it does not, the pre-merge CI run covers unit and
  integration tests, and the end-to-end check runs locally; to be settled when
  the CI pipeline is designed.
- **16 GB headroom** for running end-to-end checks with the full stack up;
  checked during the walking skeleton.
- **Construction Verification Command**: the skeleton's proof command is
  written during Construction and must be authorised by the person then.
