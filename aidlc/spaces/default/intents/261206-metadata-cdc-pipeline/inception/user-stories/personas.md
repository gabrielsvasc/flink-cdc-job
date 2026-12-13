# Personas

Three roles, confirmed in `user-stories-questions.md` Q1. In this learning / portfolio project one person may play all three; the roles are kept apart because each one needs different proof that the pipeline works.

## P1 — Dana, data engineer (primary)

- **Role:** registers PostgreSQL tables for replication into the lakehouse.
- **Goals:** add a table by writing one metadata entry, with no new job, redeploy or code change (requirements.md FR1.2); find out at once when an entry is wrong, and why.
- **Pain points:** today every replicated table means a new pipeline job (intent-statement.md); errors found late, after data was written wrongly.
- **Context:** edits metadata directly (there is no user interface); reads the logs for refusals and errors.
- **Touches:** FR1, FR2.1, FR3, FR4, NFR2, NFR9.

## P2 — Victor, demo viewer (secondary)

- **Role:** a reviewer, interviewer or peer who watches the demo and judges whether it does what it claims.
- **Goals:** see with his own eyes that the lakehouse matches the source, and that changes arrive within a minute.
- **Pain points:** claims without evidence; checks that only count rows and miss wrong values.
- **Context:** runs or watches the comparison check and lakehouse queries; repeats the freshness measurement from the README.
- **Touches:** FR6, FR7, FR8, NFR1, NFR3.

## P3 — Olga, developer-operator (secondary)

- **Role:** builds and runs the local stack on one 16 GB machine.
- **Goals:** start everything with one command, drive load with the generator, survive restarts without losing data, keep the stack healthy (compaction).
- **Pain points:** a stack that needs many manual steps; memory exhaustion; small-file build-up in the lakehouse.
- **Context:** Docker Compose, Maven, GitHub Actions; follows team-practices.md.
- **Touches:** FR5, FR9, NFR4–NFR9.

## Relationships and priority

| Priority | Persona | Why |
|---|---|---|
| 1 | P1 Dana | The project's core promise (a table is metadata, not a job) is hers. |
| 2 | P2 Victor | The demo succeeds only if he is convinced; his checks prove fidelity and freshness. |
| 3 | P3 Olga | Enables the other two; her stories are the platform both rely on. |

Dana registers tables that Olga's stack replicates; Victor checks the result of both.
