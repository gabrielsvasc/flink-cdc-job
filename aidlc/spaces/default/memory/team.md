# Team-Level Rules

> This team's affirmed practices and corrections. Loaded after `org.md` as
> strict-additive guidance.
> Populated by the practices-discovery affirmation gate. Edit at the gate,
> not directly.

## Way of Working

We are one developer working in one repository. `master` is our single trunk and
stays runnable. Each piece of work lives on a short-lived branch cut from
`master` and lands back on `master` as one squash commit, so `master` reads as
one commit per piece of work. There are no `develop` or release branches. The
current `feature/backend-app` branch is one of these short-lived branches and
lands on `master` like any other.

- **Integration branch**: master
- **Branching model**: trunk-based, with short-lived branches cut from `master`.
- **Merge style**: squash-merge into `master`, one commit per piece of work
  (per Bolt), named after it.
- **Gate before landing**: the build and tests pass in GitHub Actions before a
  change lands on `master` (see Testing Posture).
- **Review**: self-review plus the workflow's own checks and approval gates;
  there is no second human reviewer.
- **Commits we ask for** go on the branch we are on; the framework creates
  branches only for its own Construction worktrees.

## Walking Skeleton

We build a thin end-to-end slice first: a walking skeleton is a minimal version
that runs the whole way through, built first to prove the pieces connect before
the real features go in.

- **Stance**: yes, skeleton first.
- **Slice**: one PostgreSQL table, captured through Kafka, processed by the
  metadata-driven Flink job and written to its Iceberg table, reproducing
  inserts, updates and deletes, all running locally on Docker.
- **Proof**: one documented local command starts the stack, writes rows to
  PostgreSQL (including an update and a delete) and shows the result in the
  Iceberg table. This command is the candidate Construction Verification
  Command, chosen when Construction starts.
- **Order**: the time-boxed experiment (can a running pipeline pick up a new
  table without a restart?) runs first, as the scope document sequences it; the
  walking skeleton follows it, and the remaining work builds on the approved
  skeleton.

## Testing Posture

Tests are part of every piece of work, not a later phase.

- **Methodology**: custom
- **Ordering**: For each piece of work we first write the end-to-end check that proves its behaviour, then implement the code, then write and run the unit tests for each layer before moving on.
- **Methodology evidence**: affirmed in the practices interview as a mix:
  end-to-end checks are written before the code, unit tests after it. Neither
  pure TDD nor pure test-after describes that, so the methodology is `custom`.
- **Coverage floor**: 80% line coverage, measured on all our Java code except
  generated code and the job's start-up / wiring code.
- **CI**: the Maven build and tests run in GitHub Actions and must pass before a
  change lands on `master`.
- **Build tool**: Maven; tests and coverage run as part of the Maven build.
- **Test types**: end-to-end checks against the local stack (the
  source-vs-lakehouse comparison check is one of them); unit tests for each
  layer of our Java code; integration tests where a layer talks to PostgreSQL or
  Kafka.
- **Machine limit**: end-to-end checks must fit the 16 GB local machine with the
  stack running; we keep them few and focused.

## Guard Policy

<!-- Affirmed by the team. Mode: strict, relaxed, or off. Strict here holds for every intent, whatever one person asks in chat; relaxed or off here applies to every intent whose policy came from its scope, unless project.md or the person sets another; changing this line changes it. A section under the retired Change Control heading, written by an earlier release, is still read. -->

## Deployment

There is no staging or production environment in the first version; the
project runs locally only.

- **Environment**: one local Docker Compose environment on one machine
  (16 GB RAM or more).
- **How we deploy**: by hand. One documented command builds from `master`,
  starts the local Docker Compose stack and runs a smoke check. Nothing deploys
  automatically when `master` changes.
- **Done means smoke passes**: a deployment counts only when the smoke check
  passes (rows written in PostgreSQL appear in the Iceberg table).
- **Releases**: git tags on `master` (for example `v0.1.0`) mark demo
  milestones. No release branches.
- **Rollback**: check out the previous tag, rebuild, and recreate the
  containers. Data is synthetic, so recreating volumes loses nothing of value.
- **Budget**: free and open-source tools only; no paid services or cloud spend.

## Code Style

Style is enforced by the build, not argued by hand.

- **Formatter**: an automatic Java formatter runs in the Maven build.
- **Static checker**: a static checker (for example Checkstyle) runs in the same
  build; a failure blocks the change from landing on `master`.
- **Naming**: idiomatic Java (PascalCase classes, camelCase methods and fields,
  UPPER_SNAKE_CASE constants, lowercase dotted package names). No extra
  project-wide naming rules.
- **Agent suggestions**: agents read the formatter and static-checker
  configuration first and only suggest style changes it does not already cover.
## Forbidden

<!-- Team-specific forbidden patterns -->

## Mandated

<!-- Team-specific mandates -->

## Corrections

<!-- Self-learning loop appends here. -->
