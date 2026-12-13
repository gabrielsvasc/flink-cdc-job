## Review

**Verdict:** READY
**Reviewer:** aidlc-architecture-reviewer-agent
**Date:** 2026-12-08T23:52:12Z
**Iteration:** 2
**Verdict Dictated:** no

### Findings

| ID | Severity | Location | Finding | Required action | Status |
|---|---|---|---|---|---|
| R-01 | Major | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/construction/u1-walking-skeleton/infrastructure-design/infrastructure-specification.md > Infrastructure Services; cicd-pipeline.md > Full-stack check | The smoke check and `verify.sh` must read the Iceberg table (performance-design says the smoke check polls the lakehouse table "through the query surface"; the Construction Verification Command depends on it). No service in the stack provides a query surface (no Trino, Spark, DuckDB or similar), and the design names no library path (for example the Iceberg Java API through the REST catalog) or the endpoints it needs. components.md already leaves the query engine as an open tech-stack decision. The proof of the walking skeleton therefore has no infrastructure behind it. | Decide how the smoke check reads Iceberg: add a pinned query service to the stack with its memory limit inside the 12 GB cap, or state that the check uses the Iceberg library against the REST catalog and MinIO. Add the choice to the services table and update the memory budget. | Resolved (reviewer) |
| R-02 | Major | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/construction/u1-walking-skeleton/infrastructure-design/infrastructure-specification.md > Deployment (Networking) | Networking says only that published ports bind to `127.0.0.1`. The design does not list which service publishes which port, or whether `cdc-control` and the smoke check run on the host or inside a container. They must reach PostgreSQL, Connect REST, Flink REST, Schema Registry, Kafka and MinIO. Two traps follow: Kafka needs separate internal and host-facing listeners, and the Iceberg REST catalog hands clients the MinIO endpoint, which is an internal hostname a host-side client cannot resolve. The CI port check also has nothing to check against. | Add a port and network table: service, container port, published `127.0.0.1` host port, and who uses it. State where `cdc-control` and the smoke check run, and how the Kafka listeners and the catalog's S3 endpoint are set so that the chosen caller can reach them. | Resolved (reviewer) |
| R-03 | Major | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/construction/u1-walking-skeleton/infrastructure-design/infrastructure-specification.md > Infrastructure Services (`jobmanager`, `connect`, `minio-setup`) | Only one start-order rule is given (`minio-setup` before Flink and the catalog). The rest of the chain (Kafka before Connect and Schema Registry, Schema Registry and PostgreSQL before Connect, catalog before the Flink job, and so on) is unstated. The image contents are also incomplete. The Flink image lists Iceberg, Kafka and Avro connector jars but no S3 filesystem plugin, which the checkpoints to `s3://cdc-state` and the Iceberg S3 file access need. The Debezium Connect image does not ship the Confluent Avro converter that C4 with Confluent Schema Registry needs. A developer would have to guess both. | Add a `depends_on` table (service, waits for, condition). List the additions to each custom or extended image: the Flink S3 plugin and Iceberg S3 bundle, the Confluent Avro converter and the config provider for Connect, and which Schema Registry and Connect internal topics are set to replication factor 1. | Resolved (reviewer) |
| R-04 | Minor | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/construction/u1-walking-skeleton/infrastructure-design/cicd-pipeline.md > CI stage 4 and infrastructure-specification.md > `minio-setup` | CI fails any service without `mem_limit` and sums all limits, but `minio-setup` has no stated limit and is not in the 10 GB total. | Give `minio-setup` a small `mem_limit` and include it in the sum, or state that one-shot services are exempt from the check. | Resolved (reviewer) |
| R-05 | Minor | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/construction/u1-walking-skeleton/infrastructure-design/infrastructure-specification.md > Infrastructure Services health checks | Several health checks need tools inside the image (curl, or JSON parsing for the task manager check). The MinIO and minimal Iceberg REST images may not carry them, and this is not recorded as an assumption. | Name the health-check tool for each image, or record it as an assumption to be confirmed in Code Generation. | Resolved (reviewer) |
| R-06 | Minor | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/construction/u1-walking-skeleton/infrastructure-design/infrastructure-specification.md > Storage | There is no disk budget for the three named volumes. Kafka keeps 7 days of topics and Flink keeps 3 saved states every 10 s, so disk use on the 16 GB machine is unbounded in the design. | Add an approximate disk budget or a cleanup note, or record it as an open question. | Resolved (reviewer) |
| R-07 | Minor | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/construction/u1-walking-skeleton/infrastructure-design/traceability.json > upstream_ids | CI enforces NFR7.1, NFR7.2, NFR7.3 and NFR8.3 (cicd-pipeline.md), but none of them appears in `upstream_ids` or `coverage`. | Add them if they are infrastructure-relevant upstream IDs, or confirm that they are out of scope. | Resolved (reviewer) |
| R-08 | Minor | aidlc/spaces/default/intents/261206-metadata-cdc-pipeline/construction/u1-walking-skeleton/infrastructure-design/infrastructure-specification.md > Infrastructure Services (`jobmanager`) and Lakehouse read path | The Iceberg Flink runtime generally needs Hadoop classes on the main classpath for catalog and table loading. The `flink-s3-fs-hadoop` plugin loads in an isolated plugin classloader and does not supply them. The SQL client query path and the job's catalog access could therefore fail at class loading, and the image-additions list does not mention it. | Add a line to the `jobmanager` image additions saying how Hadoop client classes reach the Flink classpath (for example a pinned hadoop-client or Hadoop-free bundle), or record this as an assumption to confirm in Code Generation. | New |

> R-01 Reviewer note: New "Lakehouse read path" section: smoke check and checker read Iceberg in Java via the REST catalog client and S3FileIO inside the `tools` container; documented query uses the Flink SQL client with catalog `lake`. `tools` (512 MB) is in the memory total.

> R-02 Reviewer note: Networking table gives internal address and host port per service, a separate Kafka `HOST` listener, and states all our commands run in the `tools` container, so `minio:9000` from the catalog resolves.

> R-03 Reviewer note: "Start order" section gives a `depends_on` chain with `service_completed_successfully` for `minio-setup`. Image additions are listed for `connect` (Confluent Avro converter) and `jobmanager`/`taskmanager` (Iceberg AWS bundle, `flink-s3-fs-hadoop` plugin). Replication factor 1 is stated for the Connect, Schema Registry and Kafka internal topics.

> R-04 Reviewer note: `minio-setup` has a 128 MB limit and is counted. Limits: 1+1.5+1.5+0.5+1+3+0.5+1 = 10 GB, plus 0.128 and 0.5 = about 10.6 GB, which matches the stated total.

> R-05 Reviewer note: The health-check tooling paragraph says each image uses a tool already present or a small copied binary, confirmed in Code Generation.

> R-06 Reviewer note: Disk section sets an expectation of under 20 GB, has `verify.sh` print volume sizes, and says `reset` frees them.

> R-07 Reviewer note: `traceability.json` now lists NFR7.1 to NFR7.3 and NFR8.3 with CI stage targets.

### Validation Tool Results

| Tool | Result | Interpretation |
|---|---|---|
| None listed in stage frontmatter | n/a | Memory total and traceability coverage were checked by hand and are consistent. |

### Summary

All seven prior findings are resolved. The design now names the Iceberg read path, the network and port layout, start order, image additions and the memory budget, so a developer can build the local stack from it. One Minor classpath concern remains for Code Generation to confirm.
