# NFR Requirements — u1-walking-skeleton — Questions

Context: the walking skeleton sets up the stack that every later unit builds on, so its technology choices and memory budget hold for the whole project. The load targets (NFR1 freshness and NFR3 throughput at 1,000 changes per second) are measured in U6. The skeleton only has to keep its smoke check within 2 minutes. The change-capture tool follows from the event format fixed in Contract Design: its envelope (`before`, `after`, `op`, `source.lsn`) is the Debezium PostgreSQL connector's, running on Kafka Connect. Exact versions are pinned in Code Generation after their compatibility is checked (NFR8).

## Q1. [Architect] Where does the lakehouse keep its table catalog and its data files?

A. An Iceberg REST catalog service, with data files in a local S3-compatible object store (MinIO). This is closest to a real lakehouse, free, and two more containers (recommended)
B. A JDBC catalog stored in the same PostgreSQL, with data files in MinIO. One container fewer, but the catalog shares the source database
C. A file-system catalog on a shared Docker volume, with no object store. This is the simplest, but furthest from how lakehouses usually run
D. Not yet defined
X. Other (please specify)

[Answer]: A

## Q2. [Architect] Which Flink release line?

A. Flink 1.20, the final 1.x line, which the Iceberg Flink connector has supported for longest (recommended)
B. Flink 2.x: newer, but the connectors have had less time on it
C. Not yet defined
X. Other (please specify)

[Answer]: A

## Q3. [Architect] Which Java version for our code?

A. Java 17, which every chosen component runs on (recommended)
B. Java 21
C. Not yet defined
X. Other (please specify)

[Answer]: A

## Q4. [Architect] How is memory shared on the 16 GB machine?

A. Every container gets a fixed memory limit, set from the skeleton on. All limits add up to at most 12 GB, which leaves 4 GB for the operating system and the generator (recommended)
B. No limits in the skeleton; set them in U6 when load is measured
C. Not yet defined
X. Other (please specify)

[Answer]: A

## Consolidated Summary Confirmation

- Lakehouse: an Iceberg REST catalog service, with data files in MinIO (Q1)
- Flink 1.20 and Java 17. Exact versions are checked for compatibility and pinned in Code Generation (Q2, Q3)
- Memory: every container has a fixed limit, and all limits add up to at most 12 GB (Q4). The starting split is:
  - PostgreSQL 1 GB, Kafka (one broker, no ZooKeeper) 1.5 GB, Kafka Connect with the Debezium PostgreSQL connector 1.5 GB, Schema Registry 0.5 GB
  - Flink job manager 1 GB, task manager 3 GB
  - REST catalog 0.5 GB, MinIO 1 GB

  That totals 10 GB, which leaves 2 GB of headroom inside the 12 GB budget
- Defaults (correct any of them):
  - **Performance:**
    - each smoke-check phase completes within 2 minutes
    - a 10,000-row table is fully copied within 2 minutes
    - the load targets (NFR1, NFR3) are measured in U6
  - **Security:**
    - every port is bound to localhost only
    - passwords and MinIO keys live only in `.env`
    - each tool uses its own database user: one with replication rights for capture, one read-only for the checker, and one for setup and the smoke check's marker row
    - there is no TLS, which is accepted for a local-only demo
  - **Reliability:**
    - the job saves its state every 10 seconds (the commit interval) to MinIO, with exactly-once commits
    - topics are kept for 7 days so a fresh start can re-read them
    - a single broker with no replication is accepted for a local demo
  - **Observability:** structured logs; every refusal and error names its table (NFR9); no dashboard
  - **Build:**
    - a Google-style Java formatter check, Checkstyle and a JaCoCo 80% line-coverage gate, all in the Maven build and in GitHub Actions
    - a check that fails the build on any unpinned image or dependency version

Does this all look correct before I generate the artifact?

- Looks correct
- Request changes

[Answer]: Looks correct
