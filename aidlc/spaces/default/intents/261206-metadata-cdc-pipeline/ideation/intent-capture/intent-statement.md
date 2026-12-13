# Intent Statement — Metadata-Driven CDC Pipeline

## Problem Statement

Build a full change-data-capture (CDC) project using Flink, Kafka, Iceberg and PostgreSQL, in which the Flink job is metadata-driven: adding a new table means adding a metadata entry, not building a new job. [desc]

The project is a learning / reference / portfolio piece whose purpose is to demonstrate this architecture end to end. [Q1]

## Target Customer

The audience the project is built to demonstrate for is a data / platform engineering team whose pain is having to operate one pipeline job per replicated table. [Q2] [Q11]

There is no real customer today: the platform team is the target audience the reference project demonstrates for, not a current user. [Q11]

## Success Metrics

| Metric | Target | Source |
|--------|--------|--------|
| Onboarding a new table | Replicating a new table requires only adding a metadata entry: no new job, no redeploy, no code change | [Q3] |
| Onboarding without interruption | A newly registered table starts replicating within minutes while the pipeline keeps running, with no restart | [Q10] |
| Freshness | A change in PostgreSQL is visible in the lakehouse within 1 minute | [Q3] [Q9] |

## Initiative Trigger

The initiative exists to learn and demonstrate the architecture (study, portfolio, proof). [Q4]

## Initial Scope Signal

- Workflow-selected scope: `mvp`. [scope]
- Product boundary — the first version does not include a production cloud deployment; it runs locally or in a demo environment only. [Q8]
- Product boundary — the first version supports PostgreSQL as its only source database. [Q8]
- Product boundary — the first version has no user interface for managing table metadata; metadata is edited directly. [Q8]

## Assumptions & Open Questions

- [assumption] "Within minutes" for onboarding a new table has no exact upper bound yet; it is assumed to be fixed as a measurable number during requirements analysis.
