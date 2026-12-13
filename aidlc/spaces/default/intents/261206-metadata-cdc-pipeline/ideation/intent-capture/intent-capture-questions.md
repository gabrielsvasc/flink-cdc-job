# Intent Capture & Framing — Questions

## Sources

- [desc] Initial description: "I want to build a full CDC project using flink, kafka, iceberg and postgresql.\nThe flink job must be metadata-driven, turning every new table in a metadata NOT a job."
- [scope] Workflow-selected scope: `mvp`.

## Q1. [Product owner] What business problem is this solving?

Context: the description says *what* to build (a metadata-driven CDC pipeline) but not *why*. The answer shapes how success is measured.

A. Replicating each new database table today means building and deploying a separate pipeline job, which is slow and costly to maintain
B. The organisation needs an analytics copy of its operational PostgreSQL data in a lakehouse, kept continuously up to date
C. This is a learning / reference / portfolio project to demonstrate the architecture end to end
D. Not yet defined
X. Other (please specify)

[Answer]: C

## Q2. [Product owner] Who is the customer, and what pain are they experiencing?

Context: tells us whose needs the first version must satisfy.

A. Internal data consumers (analysts, BI, data scientists) who wait too long for new tables to become available
B. The data / platform engineering team that operates the pipelines and is burdened by one job per table
C. Myself (a personal or portfolio project, no external customer)
D. Not identified
X. Other (please specify)

[Answer]: B

## Q3. [Product owner] What does success look like? (select all that apply)

Context: success metrics must be measurable; pick the outcomes that matter and add targets if you have them (for example "under 5 minutes").

A. A new table is replicated by adding only a metadata entry — no new job, no redeploy — within a target time
B. Freshness: a change in the source database is visible in the lakehouse within a target delay
C. Correctness: replicated data matches the source (row counts / checksums), including updates and deletes
D. Not yet defined
X. Other (please specify)

[Answer]: A, B

## Q4. [Product owner] What triggered this initiative now?

Context: the trigger tells us which constraint matters most (time, cost, learning).

A. The current per-table approach no longer scales as tables keep being added
B. A new analytics / lakehouse initiative needs the data
C. Learning or demonstrating this architecture (study, portfolio, proof for the team)
D. Not yet defined
X. Other (please specify)

[Answer]: C

## Q5. [Product owner] Who are the key stakeholders, and what does each care about?

Context: used to build the stakeholder map; pick what is true today, not what might be.

A. Just me — I build it and I use it
B. Me plus data consumers who read the lakehouse tables
C. A team: engineers who build/operate it, a lead who sets priorities, and data consumers
D. Not identified
X. Other (please specify)

[Answer]: A

## Q6. [Product owner] Who decides scope and priority, and who influences those decisions?

Context: tells us whose approval counts when trade-offs come up.

A. I decide alone
B. A tech lead or manager decides; engineers and consumers influence
C. Shared between engineering and the data consumers
D. Not yet defined
X. Other (please specify)

[Answer]: A

## Q7. [Product owner] Are there communication requirements or a reporting cadence?

Context: some projects need regular demos or status reports; others need none.

A. None needed
B. Documentation (README / guides) kept up to date as milestones land
C. Regular demos or status updates to stakeholders (say how often)
D. Not applicable
X. Other (please specify)

[Answer]: A

## Q8. [Product owner] What should this first version NOT do? (select all that apply)

Context: the plan for this work is already chosen (`mvp`); this question is only about what the product's first version leaves out.

A. No production cloud deployment — it runs locally / in a demo environment only
B. No source databases other than PostgreSQL
C. No user interface for managing the table metadata (metadata is edited directly)
D. None — nothing is excluded yet
X. Other (please specify)

[Answer]: A, B, C

## Q9. [Product owner] What freshness target should the first version meet?

Context: in Q3 you chose a freshness target as a success measure but did not give a number. A measurable target is needed to know when it is met.

A. Within 1 minute of the change in PostgreSQL
B. Within 5 minutes
C. Within 15 minutes
D. Not yet defined (no fixed target for the first version)
X. Other (please specify)

[Answer]: A

## Q10. [Product owner] How quickly should a newly registered table start replicating?

Context: in Q3 you chose "a new table replicates by adding only a metadata entry" as a success measure. This asks how fast that must happen after the entry is added, without restarting anything.

A. Within a few minutes, while the pipeline keeps running (no restart)
B. On the next pipeline restart is acceptable (still no new job and no code change)
C. Within a few minutes, and existing rows in the table are copied first before live changes
D. Not yet defined
X. Other (please specify)

[Answer]: A

## Q11. [Product owner] Whose needs should the first version be designed around?

Context: in Q2 you named the data / platform engineering team as the customer, while in Q1 and Q5 this is a learning / portfolio project with you as the only stakeholder. This settles whether the platform team is a real customer or the audience the reference project is built to show.

A. The platform team is the target audience the reference project demonstrates for; there is no real customer today
B. The platform team is a real customer who will use it later
C. Only me — drop the platform team as a customer
D. Not yet defined
X. Other (please specify)

[Answer]: A

## Consolidated Summary Confirmation

- Problem: a learning / reference / portfolio project demonstrating a metadata-driven CDC pipeline end to end (Q1)
- Audience: the data / platform engineering team burdened by one pipeline job per table — the audience the project demonstrates for; no real customer today (Q2, Q11)
- Success: a new table replicates by adding only a metadata entry — no new job, no redeploy, no restart — and starts within a few minutes (Q3, Q10)
- Success: a change in PostgreSQL is visible in the lakehouse within 1 minute (Q3, Q9)
- Trigger: learning or demonstrating the architecture (Q4)
- Stakeholders: just you; you decide scope and priority alone; no communication or reporting obligations (Q5, Q6, Q7)
- Out of the first version: production cloud deployment (local / demo only), source databases other than PostgreSQL, a UI for managing table metadata (Q8)

Does this all look correct before I generate the artifact?

- Looks correct
- Request changes

[Answer]: Looks correct

## Assumption Confirmation

The intent statement carries one assumption:

- [assumption] "Within minutes" for onboarding a new table has no exact upper bound yet; it is assumed to be fixed as a measurable number during requirements analysis.

A. Accept assumptions
B. Convert to follow-up questions

[Answer]: A. Accept assumptions
