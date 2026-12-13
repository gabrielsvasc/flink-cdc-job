# Team Allocation

A **Bolt** is one build pass over a piece of the work that ends in something that runs; this project has six (B1–B6, one per unit of work). A **mob** is the group that builds a Bolt together. Here there is one mob: the AI developer builds, and the project owner (one developer, team.md) reviews and approves at each checkpoint. Team Formation did not run for the `mvp` scope, so every Bolt is planned for the AI developer.

| Bolt | Unit | Builds | Reviews and approves | Runs |
|---|---|---|---|---|
| B1 | U1 u1-walking-skeleton | aidlc-developer-agent (AI) | Project owner — walking-skeleton checkpoint | Alone, first |
| B2 | U5 u5-consistency-checker | aidlc-developer-agent (AI) | Project owner | Parallel group |
| B3 | U3 u3-change-fidelity | aidlc-developer-agent (AI) | Project owner | Parallel group |
| B4 | U4 u4-load-generator | aidlc-developer-agent (AI) | Project owner | Parallel group |
| B5 | U2 u2-registration-rules | aidlc-developer-agent (AI) | Project owner | Parallel group |
| B6 | U6 u6-operations-and-proof | aidlc-developer-agent (AI) | Project owner | Alone, last |

## Notes

- **Parallel group (B2–B5):** built side by side, each in its own copy of the project. The project owner reviews them as they finish, in priority order B2, B3, B4, B5 (risk first, Q1).
- **Capacity:** one reviewer. Four parallel Bolts mean four reviews arriving close together, which is the main cost of building side by side for a solo developer.
- **No Program Board:** with a single team, a cross-team board is not needed.

## Sources

- `inception/delivery-planning/bolt-plan.md`
- `aidlc/spaces/default/memory/team.md` (Way of Working: one developer, self-review plus the workflow's checks)
- `inception/delivery-planning/delivery-planning-questions.md` [Q3]

## Assumptions & Open Questions

- [assumption] Review capacity for four near-simultaneous checkpoints is acceptable. Construction can be switched back to one unit at a time at any point.
