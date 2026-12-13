# Discovered Rules — Metadata-Driven CDC Pipeline

Hard constraints the person stated in the practices interview (Q9).

## Mandated

- ALWAYS pin the versions of PostgreSQL, Kafka, Flink, Iceberg and their connectors.

## Forbidden

- NEVER load real or personal data into the pipeline; use synthetic data only.
- NEVER commit credentials or secrets to the repository.
