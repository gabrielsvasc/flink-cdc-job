# Feasibility & Constraints — Questions

Context carried from Intent Capture: a learning / portfolio project, runs locally or in a demo environment only, PostgreSQL is the only source, you are the only stakeholder, freshness target of 1 minute, new tables onboarded through metadata with no restart. Systems to integrate with are limited to the stack you named (PostgreSQL, Kafka, Flink, Iceberg), and no AWS accounts are involved because cloud deployment is out of the first version, so those topics are not asked again.

## Q1. [Developer] How familiar are you with the stack?

Context: the biggest feasibility risk in a solo learning project is the learning curve; this sets how much the design should lean on familiar pieces.

A. Comfortable with Java, Flink and Kafka already
B. Know Kafka and PostgreSQL well; Flink is new to me
C. New to most of the stack — that is part of the point
D. Not yet defined
X. Other (please specify)

[Answer]: A

## Q2. [Developer] Which language should the pipeline code be written in?

Context: Flink supports several languages, and the choice affects which libraries are available for metadata-driven routing and lakehouse writes.

A. Java
B. Python (PyFlink)
C. Mostly Flink SQL, with a little Java where needed
D. No preference — choose what fits best
X. Other (please specify)

[Answer]: A

## Q3. [Operations] What machine will run the local environment?

Context: PostgreSQL, Kafka, Flink and an Iceberg catalog with storage together need a fair amount of memory; this checks the demo can run where you have it.

A. 16 GB RAM or more, with Docker available
B. 8–16 GB RAM, with Docker available
C. Less than 8 GB RAM, or no Docker
D. Not yet defined
X. Other (please specify)

[Answer]: A

## Q4. [Product owner] What is the timeline?

Context: decides how much fits in the first version.

A. A few weeks of part-time work
B. One to two months
C. No deadline
D. Not yet defined
X. Other (please specify)

[Answer]: A

## Q5. [Product owner] What is the budget?

Context: rules out paid tools or services if there is no budget.

A. Zero — free and open-source tools only, running locally
B. Small cloud or tooling spend is acceptable later, but not for the first version
C. Not a constraint
D. Not yet defined
X. Other (please specify)

[Answer]: A

## Q6. [Compliance] What kind of data will flow through the pipeline?

Context: real personal or regulated data would bring obligations (for example GDPR); synthetic data brings none.

A. Synthetic / generated demo data only — no regulatory obligations
B. Public open datasets
C. Real data that may include personal information
D. Not yet defined
X. Other (please specify)

[Answer]: A

## Q7. [Product owner] What change volume must the 1-minute freshness target hold under?

Context: the review of the intent statement noted that "within 1 minute" has no load conditions; whether it is feasible depends on how many changes per second the demo produces.

A. Small — a handful of tables, under 100 changes per second in total
B. Moderate — up to about 1,000 changes per second
C. High — 10,000 or more changes per second
D. Not yet defined
X. Other (please specify)

[Answer]: B

## Q8. [Product owner] How completely must changes be reproduced in the lakehouse?

Context: the description says "full CDC project", but no success measure covers correctness of updates and deletes yet. Reproducing deletes and updates exactly is harder than appending a change history.

A. Inserts, updates and deletes — each lakehouse table matches its source table
B. Inserts and updates only — deletes are not applied
C. An append-only history of every change is enough (no current-state table)
D. Not yet defined
X. Other (please specify)

[Answer]: A

## Q9. [Architect] What should happen when a source table's columns change?

Context: column changes on a source table are a known difficulty for metadata-driven pipelines; this decides whether the first version must handle them.

A. Added columns are picked up automatically; other changes (drop, rename, type change) need manual handling
B. Any column change needs manual handling in the first version
C. Column changes are out of scope for the first version
D. Not yet defined
X. Other (please specify)

[Answer]: A

## Consolidated Summary Confirmation

- Skills: comfortable with Java, Flink and Kafka already (Q1)
- Language: the pipeline code is written in Java (Q2)
- Machine: 16 GB RAM or more, with Docker available (Q3)
- Timeline: a few weeks of part-time work (Q4)
- Budget: zero; free and open-source tools only, running locally (Q5)
- Data: synthetic / generated demo data only; no regulatory obligations (Q6)
- Load: the 1-minute freshness target must hold at up to about 1,000 changes per second (Q7)
- Fidelity: inserts, updates and deletes are reproduced; each lakehouse table matches its source table (Q8)
- Column changes: added columns are picked up automatically; drop, rename and type change need manual handling (Q9)

Does this all look correct before I generate the artifact?

- Looks correct
- Request changes

[Answer]: Looks correct
