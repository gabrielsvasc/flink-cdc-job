# Unit Dependencies

Topology only. This file does not choose a build order or a critical path beyond the skeleton; Delivery Planning does that.

## Edge block

```yaml
units:
  - name: u1-walking-skeleton
    kind: service
    depends_on: []
  - name: u2-registration-rules
    kind: service
    depends_on: [u1-walking-skeleton]
  - name: u3-change-fidelity
    kind: service
    depends_on: [u1-walking-skeleton]
  - name: u4-load-generator
    kind: service
    depends_on: [u1-walking-skeleton]
  - name: u5-consistency-checker
    kind: service
    depends_on: [u1-walking-skeleton]
  - name: u6-operations-and-proof
    kind: service
    depends_on: [u2-registration-rules, u3-change-fidelity, u4-load-generator, u5-consistency-checker]
```

## Dependency graph

```mermaid
flowchart LR
  U1[u1-walking-skeleton] --> U2[u2-registration-rules]
  U1 --> U3[u3-change-fidelity]
  U1 --> U4[u4-load-generator]
  U1 --> U5[u5-consistency-checker]
  U2 --> U6[u6-operations-and-proof]
  U3 --> U6
  U4 --> U6
  U5 --> U6
```

Text fallback: U2, U3, U4 and U5 each depend on U1. U6 depends on U2, U3, U4 and U5. The arrows point from a dependency to the unit that needs it. The graph has no cycles.

## Why each edge exists

| Unit | Depends on | Why |
|---|---|---|
| U2 | U1 | Extends U1's catalog, controller and writer; its end-to-end checks run on U1's stack and restart command |
| U3 | U1 | Extends U1's router and writer; its checks run on U1's stack |
| U4 | U1 | Its end-to-end check writes to U1's PostgreSQL and uses U1's Maven build |
| U5 | U1 | Builds on U1's minimal comparison and the shared column-name constants; its checks compare U1's tables |
| U6 | U2, U3, U4, U5 | Its proofs (restart, sustained load, freshness) need the generator, the checker and full pipeline behaviour |

## Walking skeleton

U1 is the first unit in every valid order and the integrated slice. It runs on its own: one table end to end, with inserts, updates and deletes, started by one command, with a smoke check. No later unit is needed for it to run. Its start-and-smoke command is the candidate Construction Verification Command (team-practices.md).

## Integration points

| Between | Kind | What crosses |
|---|---|---|
| U1 ↔ U2, U3 | Shared code (job and control tool modules) | Metadata entries, change records, lakehouse table specs |
| U2 → job | Shared data | Registration records in the PostgreSQL control schema (ADR-005) |
| U1, U3 → U5 | Shared data and constants | Lakehouse tables; the change-time column names |
| U4 → pipeline | Shared data | Rows in the source PostgreSQL tables |
| U6 → all | Commands | Start, restart, compaction; runs the generator and the checker |

## Parallel development

After U1, the units {U2, U3, U4, U5} have no edges between them and may be built at the same time (Q3). Each must pass with its own code, U1, and the project as it stands. U6 waits for all four.
