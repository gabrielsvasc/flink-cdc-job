# User Stories — Story Plan and Questions

## Story plan (proposed)

- **Personas:** three roles drawn from the requirements — a data engineer who registers tables, a demo viewer (reviewer or interviewer) who judges the result, and the pipeline developer-operator who runs the local stack.
- **Format:** "As a [persona], I want [goal], so that [benefit]", INVEST, 3–6 Given/When/Then acceptance criteria each (inception guardrails).
- **Priority:** MoSCoW, inherited from requirements.md (Must / Should / Could).
- **Breakdown:** chosen in Q2 below.

Already settled upstream and not asked again: priorities, refusal rules, the comparison check, freshness and onboarding thresholds, supported types.

## Q1. [Product owner] Who are the personas the stories are written for?

A. Three: data engineer (registers tables), demo viewer (judges the result), developer-operator (runs the stack)
B. Two: data engineer and developer-operator; the demo viewer's needs folded into the engineer's stories
C. One: "pipeline engineer" covering every role
D. Not yet defined
X. Other (please specify)

[Answer]: A

## Q2. [Product owner] How should stories be grouped?

A. By the journey of a table: register → copy existing rows → stream changes → verify → operate
B. By persona
C. By requirement group (FR1–FR9), one epic per group
D. Not yet defined
X. Other (please specify)

[Answer]: A

## Q3. [Quality engineer] The review at the last step left five open points you accepted as risk (freshness timestamps vs. the checksum and deletes; editing / re-registering / dropped tables; onboarding bound when onboarding is only Should; the backlog criterion's tolerance; NULLs and precision). Should the stories settle them in their acceptance criteria?

A. Yes — settle all five in the acceptance criteria, each marked so you can check it at the gate
B. Settle only the freshness one (R-01); leave the others to design
C. No — leave all five to later design stages
D. Not yet defined
X. Other (please specify)

[Answer]: A

## Q4. [Developer] How large should a story be?

A. Small: one behaviour each, about 1–3 days of part-time work (more stories, each its own end-to-end check)
B. Medium: one capability each (e.g. "deletes, updates and inserts" in one story)
C. Not yet defined
X. Other (please specify)

[Answer]: A

## Consolidated Summary Confirmation

- Personas: three — data engineer (registers tables), demo viewer (judges the result), developer-operator (runs the stack) (Q1)
- Grouping: by a table's journey — register → copy existing rows → stream changes → verify → operate (Q2)
- Size: small stories, one behaviour each, about 1–3 days part-time, each with its own end-to-end check (Q4)
- The five open points are settled in acceptance criteria as follows (Q3):
  - R-01: each lakehouse table carries two extra columns, the source change time and the lakehouse write time; they are left out of the checksum; the freshness sample uses inserts and updates only, and deletes are proven by the comparison check (the key is gone), not timed
  - R-02: changing an existing entry's target or partitioning is refused (remove and re-register instead); re-registering a removed entry empties its lakehouse table and copies the source again; a dropped source table stops that table's replication with a logged error while the other tables keep running, and its lakehouse table stays
  - R-03: the 2-minute onboarding bound applies only if onboarding while running is delivered, and includes the initial copy for a table of up to 100,000 rows
  - R-04: "no growing backlog" means that, after 10 minutes at 1,000 changes/s, a fresh sample of at least 20 changes still meets the freshness rule (95% within 60 s, none over 2 minutes)
  - R-05: NULL is carried as NULL (distinct from an empty string, also in the checksum); timestamps keep microsecond precision; numeric keeps its source precision and scale

Does this all look correct before I generate the artifact?

- Looks correct
- Request changes

[Answer]: Looks correct
