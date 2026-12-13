# Delivery Planning — Questions

Context: six units of work with this graph (unit-of-work-dependency.md): U1 walking skeleton first; then U2 registration rules, U3 change fidelity, U4 load generator and U5 consistency checker, which do not depend on each other; then U6 operations and proof. A **Bolt** is one build pass over a piece of the work that ends in something that runs. The team builds a **walking skeleton** first (the smallest version that runs end to end) (team.md). Nothing outside the project blocks the work: everything is local, open-source images and synthetic data, built by one developer with the AI.

## Q1. [Delivery lead] After the walking skeleton, what order should the middle units follow?

A. Risk first: U5 checker and U3 change fidelity, then U4 generator, then U2 registration rules. The checker becomes the oracle early, and the hardest correctness work is proven before the rest (recommended)
B. Value first: U2 registration rules (the core "metadata, not a job" promise) and U4 generator, then U3 and U5
C. Score each unit with WSJF (weighted shortest job first: value plus urgency plus risk reduction, divided by size) and follow the scores
D. Not yet defined
X. Other (please specify)

[Answer]: A

## Q2. [Delivery lead] How big is one Bolt?

A. One unit per Bolt: six Bolts, each ending in its unit's end-to-end check (recommended: small batches, clear done)
B. Bundle related units: for example U4 and U5 together, then U2 and U3 together
C. Thin slices that cut across units
D. Not yet defined
X. Other (please specify)

[Answer]: A

## Q3. [Delivery lead] During construction, are units built one at a time or side by side?

Context: you allowed parallel units in the plan. Building side by side means U2–U5 are designed together stage by stage and then coded at the same time in separate copies of the project. One at a time means each unit goes from design to code to its checkpoint before the next starts.

A. One at a time: each unit's design, code and checkpoint finish before the next unit starts (recommended for one developer: easier to review, and lessons from one unit feed the next)
B. Side by side for U2–U5 after the skeleton: design stages run across all four, then their code is built in parallel
C. Not yet defined
X. Other (please specify)

[Answer]: B

## Q4. [Delivery lead] What worries you most about this build, so we tackle it early?

A. The hand-over from copying existing rows to streaming changes (no gaps, no duplicates)
B. Hitting 1-minute freshness at 1,000 changes per second on a 16 GB machine
C. The Avro and schema registry set-up, and type fidelity through it
D. Not yet defined
X. Other (please specify)

[Answer]: C

## Consolidated Summary Confirmation

- Bolts: one unit per Bolt, six Bolts in all (Q2)
- Order: Bolt 1 is the walking skeleton (U1). Then risk first: U5 checker and U3 change fidelity lead the middle group, U4 generator next, then U2 registration rules. Bolt 6 is U6 operations and proof (Q1)
- Execution: after the skeleton, U2–U5 are built side by side. Their design stages run across all four, then their code is built in parallel, each in its own copy of the project. Construction is now set to run stage by stage with parallel builds; the skeleton still finishes first (Q3)
- Biggest worry: Avro, the schema registry and type fidelity. To tackle it early, the skeleton's `orders` table already uses every supported type family (bigint, numeric, text, boolean, date, timestamp, timestamptz), so the registry path is exercised in Bolt 1 and not first met in U3 (Q4)
- External dependencies: none beyond pinned public container images. Everything is local, synthetic and AI-built
- The team: the AI developer builds every Bolt, and you review at each checkpoint

Does this all look correct before I generate the artifact?

- Looks correct
- Request changes

[Answer]: Looks correct
