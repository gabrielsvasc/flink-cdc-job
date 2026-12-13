# Scope Definition — Questions

Context carried from earlier stages: a solo learning / portfolio project, a few weeks of part-time work, zero budget, local only, PostgreSQL as the only source, synthetic data, inserts / updates / deletes reproduced, 1-minute freshness at up to ~1,000 changes per second, added columns automatic and other column changes manual. The feasibility assessment rated the project "feasible, with conditions": onboarding a new table without a restart is the main uncertainty (R1), and the full scope may not fit the timeline (R2). Those answers are not asked again.

## Q1. [Product owner] Where must the first version stop, at minimum, if time runs short?

Context: the feasibility assessment suggested building in four steps, each a working demo: (1) one table end to end with inserts, updates and deletes; (2) many tables served by one pipeline from metadata; (3) a new table onboarded while the pipeline runs; (4) added columns picked up automatically. This sets which steps are must-have and which can slip.

A. All four steps are must-have
B. Steps 1–3 are must-have; automatic added columns can slip
C. Steps 1–2 are must-have; onboarding while running and added columns can slip
D. Only step 1 is must-have; everything else can slip
X. Other (please specify)

[Answer]: C

## Q2. [Product owner] In what order should the work be built?

Context: the riskiest promise (a new table with no restart) can be tested first, or the first visible result (one table replicating) can come first.

A. Risk first — a short experiment on onboarding without restart before anything else
B. Value first — one table end to end first, then the risky parts
C. Value first, but with the onboarding experiment early in the second week at the latest
D. No preference — choose what fits best
X. Other (please specify)

[Answer]: A

## Q3. [Product owner] If a running pipeline cannot pick up a new table without a restart, is a short automatic restart acceptable?

Context: the fallback in the feasibility assessment (R1) keeps "a metadata entry only, no code change" but drops "no restart": registering a table would trigger an automatic restart from saved state, with no data lost.

A. Yes — accept that fallback up front and design for it
B. Only if the experiment shows "no restart" is not possible
C. No — onboarding without any restart is non-negotiable, even if it needs custom work
D. Not yet defined
X. Other (please specify)

[Answer]: B

## Q4. [Product owner] How many tables should the demo replicate?

Context: "many tables from metadata" needs a concrete number to show and to test against.

A. 2–3 tables
B. 4–10 tables
C. More than 10 tables
D. Not yet defined
X. Other (please specify)

[Answer]: B

## Q5. [Product owner] Which demo pieces are part of the first version? (select all that apply)

Context: a portfolio demo usually needs more than the pipeline itself; each piece adds time, so this sets the in / out boundary.

A. A generator that produces synthetic inserts, updates and deletes at a chosen rate
B. A check that compares each source table with its lakehouse table and reports differences
C. A way to query the lakehouse tables during the demo
D. A written guide (README) explaining the architecture and how to run the demo
X. Other (please specify)

[Answer]: A, C, D

## Q6. [Product owner] Is keeping the lakehouse tables fast (compacting small files) part of the first version?

Context: frequent commits and deletes create many small files that slow reads over time (feasibility risk R4). At demo scale this can be automated, done by hand, or ignored.

A. Yes, automated — runs on a schedule as part of the demo
B. Yes, manual — a documented command run when needed
C. No — out of scope for the first version
D. Not yet defined
X. Other (please specify)

[Answer]: B

## Q7. [Product owner] Is monitoring of the pipeline part of the first version?

Context: showing lag, throughput and errors makes the 1-minute freshness target visible, but it is extra work.

A. Yes — a dashboard showing freshness, throughput and errors
B. Minimal — logs plus a way to check freshness by hand
C. No — out of scope for the first version
D. Not yet defined
X. Other (please specify)

[Answer]: C

## Q8. [Product owner] How should the first version prove its freshness and match promises?

Context: monitoring (Q7) and the source-vs-lakehouse comparison check (Q5) are out of the first version, but two success measures still need proof: a source change is visible in the lakehouse within 1 minute, and each lakehouse table matches its source table. Without some way to show them, neither can be checked.

A. By hand — the README lists queries that show freshness and match, run with the lakehouse query capability
B. Automated tests only — a test suite measures freshness and compares source with lakehouse; not a demo feature
C. Bring the comparison check back into the demo, and measure freshness by hand
D. Not proven in the first version — the measures stay as goals
X. Other (please specify)

[Answer]: C

## Consolidated Summary Confirmation

- Must-have minimum: one table end to end with inserts, updates and deletes, and many tables served by one pipeline from metadata; onboarding a new table while running and automatic added columns can slip (Q1)
- Order: risk first — a short experiment on onboarding without restart comes before anything else (Q2)
- Restart fallback: a short automatic restart is accepted only if the experiment shows "no restart" is not possible (Q3)
- Demo size: 4–10 tables (Q4)
- Demo pieces in the first version: a synthetic change generator, a way to query the lakehouse tables, and a README guide (Q5)
- Compaction: a documented manual command, run when needed (Q6)
- Monitoring: out of the first version (Q7)
- Proof: the source-vs-lakehouse comparison check is back in the demo; freshness is measured by hand (Q8)

Does this all look correct before I generate the artifact?

- Looks correct
- Request changes

[Answer]: Looks correct
