# Architecture Decision Records — Domain Design

## ADR-001: Metadata in a YAML file read at start-up; new tables picked up by a manual restart

## Status: Accepted

- **Context:** The project's core promise is that a table is a metadata entry, not a job (FR1.2). The scope sequenced an experiment to test whether a running job could pick up a new table without a restart (US1.7), with an automatic restart as the fallback (US1.8). Where entries live decides both.
- **Decision:** Entries live in a YAML file in the repository. MetadataCatalog reads it when the job or a command starts. To onboard a table, the engineer edits the file and runs one documented restart command (OperationsCommands), and the job resumes from saved state. [Q1] [Q5]
- **Consequences:**
  - Positive: this is the simplest mechanism. Entries are versioned, easy to review, and need no extra infrastructure. The Must promise still holds: no new job, no redeploy, no code change.
  - Negative: onboarding always needs a restart. US1.7 (live onboarding) and US1.8 (automatic restart) are not delivered. The onboarding experiment is no longer needed. NFR2's 2-minute bound is measured from the restart command.
  - Security: the file holds table names and options only, never credentials (NFR6). Because changes go through the repository, an onboarding is a reviewed commit.
- **Alternatives Rejected:**
  - A metadata table in PostgreSQL, streamed to the job. This enables live onboarding, but adds a second stream to the job and more moving parts.
  - A Kafka topic written by a registration command. Entries would be harder to inspect and edit.
  - A watcher that restarts the job automatically (US1.8). It adds a long-running component for a demo where a manual command is acceptable.

## ADR-002: A capture controller validates source tables before any data moves

## Status: Accepted

- **Context:** A table without a primary key (FR1.4) or with an unsupported type (FR2.5) must be refused, and existing rows must be copied before changes (FR2.1).
- **Decision:** CaptureController runs at start and restart. It validates each new or re-registered entry against the source database, adds accepted tables to the capture set, and requests the copy of their existing rows. It takes removed tables out of capture. [Q2]
- **Consequences:**
  - Positive: refusals happen before anything reaches Kafka or the lakehouse. Only registered tables flow through Kafka. Re-registration triggers a fresh copy.
  - Negative: it is one more component, and the capture-tool configuration has to stay in step with the catalog.
  - Security: the controller needs read access to source table definitions and permission to change the capture set. Credentials come from the environment (NFR6).
- **Alternatives Rejected:**
  - Capture every table and filter in the job. Tables registered later would not get their existing rows copied, unregistered data would flow through Kafka, and refusals would happen after data had moved.

## ADR-003: The Flink job is split into ChangeRouter and LakehouseWriter

## Status: Accepted

- **Context:** The job must reproduce inserts, updates and deletes, keep the last value per key, isolate schema surprises per table, and write exact values to Iceberg.
- **Decision:** There are two components. ChangeRouter reads, normalises and routes events and guards schemas. LakehouseWriter creates tables, applies changes and stamps the change times. ChangeRouter hands changes to LakehouseWriter as an event stream inside the job. [Q3]
- **Consequences:**
  - Positive: event-semantics rules can be unit-tested without Iceberg, and writing can be tested with synthetic change records. Each changes for its own reasons.
  - Negative: the boundary needs a clear change-record shape, which is settled in Functional Design.
  - Security: no new exposure. Both run inside the job with the same storage credentials, taken from the environment.
- **Alternatives Rejected:**
  - One replication-job component. It is simpler to start with, but mixes event rules with storage concerns and is harder to test in layers (team-practices.md, Testing Posture).

## ADR-004: Three tool components (generator, checker, operations)

## Status: Accepted

- **Context:** The generator (US4.1), comparison check (US4.3, US4.4), freshness helper (US4.5) and operator commands (US5.1, US5.2, US5.6) serve different people.
- **Decision:** LoadGenerator, ConsistencyChecker and OperationsCommands are separate components. ConsistencyChecker stays independent of the pipeline code it checks. [Q4]
- **Consequences:**
  - Positive: the checker can be the oracle for end-to-end checks without sharing logic with the pipeline it judges. Each tool has one user.
  - Negative: there are three small codebases or modules to maintain.
  - Security: the generator writes synthetic data only (C-R1). The checker reads both sides with read-only access.
- **Alternatives Rejected:**
  - One toolkit, which mixes users and change rates.
  - One component per tool. Smoke and restart are too small to stand alone.

## ADR-005: Registration records kept in a control schema in PostgreSQL

## Status: Proposed

- **Context:** Refusing edits to a registered entry and re-copying a re-registered one (US1.6) need the last registered state, and that state must survive restarts. The answers did not fix where it lives.
- **Decision:** MetadataCatalog keeps RegistrationRecord rows in a small control schema in the local PostgreSQL, separate from the source tables and never captured. [assumption]
- **Consequences:**
  - Positive: it reuses existing infrastructure, survives restarts and is easy to inspect.
  - Negative: the catalog now needs database access as well as the file.
  - Security: a separate schema and user, with write access limited to the catalog. Credentials come from the environment.
- **Alternatives Rejected:**
  - Flink saved state. It is lost when state is reset, and commands outside the job cannot read it.
  - A state file next to the YAML. It is easy to lose or commit by mistake.

## ADR-006: Change-time columns carried by ChangeRouter, stamped by LakehouseWriter

## Status: Accepted

- **Context:** Freshness is measured from the source change time to the lakehouse write time (FR6.1, US4.2). Both columns are left out of the checksum (US4.4).
- **Decision:** ChangeRouter carries the source change time in every change record. LakehouseWriter adds the source change time and the lakehouse write time as two extra columns on every lakehouse table. ConsistencyChecker excludes both from the checksum.
- **Consequences:**
  - Positive: freshness can be measured from the data itself, with no monitoring stack.
  - Negative: lakehouse tables have two columns more than their source, and the checksum must know their names.
  - Security: no new exposure.
- **Alternatives Rejected:**
  - Measuring freshness from logs or metrics. Monitoring is out of scope, and this would be harder for a viewer to repeat.
