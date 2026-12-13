# Risk and Sequencing Rationale

A **Bolt** is one build pass over a piece of the work that ends in something that runs. This file explains why the six Bolts are ordered as they are in `bolt-plan.md`.

## Heuristic

**Walking skeleton first, then risk first** (Q1). This is Cockburn's walking skeleton followed by Cohn's risk-first ordering: tackle what is most likely to invalidate the approach while change is still cheap. The scoring model WSJF (weighted shortest job first: value plus urgency plus risk reduction, divided by size; Reinertsen / SAFe) was offered and not chosen. With six units and one developer, an explicit risk argument is clearer than scores.

## Why B1 (walking skeleton) first

- The team's practice requires it (team.md, Walking Skeleton). Every other unit depends on it in the graph.
- It addresses the biggest worry, Avro with the schema registry and type fidelity (Q4). The starter `orders` table uses every supported type family, so the registry path is proven in the first Bolt rather than discovered in B3.
- It also proves the integration risks from feasibility early: the whole stack on one 16 GB machine, and the copy-to-stream hand-over for one table.

## Why the middle group is ordered B2 → B3 → B4 → B5

These four are built side by side (Q3). The order sets which one gets attention and review first.

| Bolt | Unit | Risk it retires | Why at this position |
|---|---|---|---|
| B2 | U5 checker | No trustworthy oracle: without it, "lakehouse matches source" is unproven | Every later end-to-end check, and the review findings on missing oracles, depend on it |
| B3 | U3 change fidelity | Silent data corruption: types, multi-table isolation, schema changes | The hardest correctness work and the biggest worry (Q4) |
| B4 | U4 generator | Cannot produce target load | Needed for the load proofs in B6; low technical risk |
| B5 | U2 registration rules | Unsafe metadata lifecycle | Highest product value, but lower technical risk; its main open point (re-registration states) is design work |

## Why B6 last

It proves the end targets (freshness, throughput, restart safety, memory) and needs the generator, the checker and full pipeline behaviour. The graph places it last.

## Deviations from topological order

None. The sequence is one valid topological order of the unit graph.

## Risks carried into Construction

| Risk | Where it is handled |
|---|---|
| Partition columns outside the row key may break upserts (contract review, accepted) | B1 Functional Design; refusal rule in B5 |
| Source replication settings (replica identity, publication) have no owner yet (contract review, accepted) | B1 Functional Design |
| Re-registration state machine and crash recovery (domain-design review, accepted) | B5 Functional Design |
| Four parallel reviews for one reviewer | Switch Construction back to one unit at a time if reviews pile up |
| Freshness at 1,000 changes per second on 16 GB (feasibility R-risk) | Measured in B6; memory limits set from B1 |

## Sources

- `inception/delivery-planning/delivery-planning-questions.md` [Q1] [Q3] [Q4]
- `inception/units-generation/unit-of-work-dependency.md`
- `inception/contract-design/contract-summary.md`; `inception/domain-design/decisions.md`
- `ideation/feasibility/raid-log.md`

## Assumptions & Open Questions

- [assumption] Risk ranking reflects the current design. It is revisited after B1's checkpoint if the skeleton surprises us.
