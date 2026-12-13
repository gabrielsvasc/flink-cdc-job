# Constraint Register — Metadata-Driven CDC Pipeline

Derived from `ideation/intent-capture/intent-statement.md` (intent-statement) and the answers in `feasibility-questions.md`. A constraint is fixed for the first version; changing one needs your explicit decision.

## Technical

| ID | Constraint | Impact | Source |
|----|-----------|--------|--------|
| C-T1 | The stack is PostgreSQL (source), Kafka, Flink and Iceberg (lakehouse) | Every design choice works within these four | [desc] |
| C-T2 | PostgreSQL is the only source database | No other source connectors in the first version | intent-statement.md |
| C-T3 | Pipeline code is written in Java | Libraries and connectors must be usable from Java | [Q2] |
| C-T4 | Runs locally (or in a demo environment) on one machine with 16 GB RAM or more and Docker | Every component must run as a local container within that memory | [Q3], intent-statement.md |
| C-T5 | Adding a table needs only a metadata entry: no new job, no redeploy, no code change | The pipeline must be generic over tables | intent-statement.md |
| C-T6 | Inserts, updates and deletes are reproduced; each lakehouse table matches its source | Lakehouse tables keep current state, not only a change history | [Q8] |
| C-T7 | Added source columns are picked up automatically; drop, rename and type change are handled manually | Only additive column changes must be automatic | [Q9] |
| C-T8 | A change is visible in the lakehouse within 1 minute at up to about 1,000 changes per second | Bounds how often data is committed | intent-statement.md, [Q7] |
| C-T9 | Metadata is edited directly; no user interface for it | No UI work in the first version | intent-statement.md |

## Organizational

| ID | Constraint | Impact | Source |
|----|-----------|--------|--------|
| C-O1 | One person builds it: you are the only stakeholder and contributor | No hand-offs; all review is self-review plus this workflow's checks | intent-statement.md |
| C-O2 | A few weeks of part-time work | Scope must be ordered so a smaller version is still a working demo | [Q4] |
| C-O3 | Zero budget: free and open-source tools only | No paid services, licences or cloud spend | [Q5] |
| C-O4 | Purpose is learning, reference and portfolio | Clarity and a runnable end-to-end demo matter more than production hardening | intent-statement.md |

## Regulatory

| ID | Constraint | Impact | Source |
|----|-----------|--------|--------|
| C-R1 | Only synthetic, generated demo data flows through the pipeline | No regulatory obligations apply; real personal data must not be loaded, or this register must be reopened | [Q6] |

## Sources

- Initial description [desc]
- Workflow-selected scope: `mvp` [scope]
- `ideation/intent-capture/intent-statement.md`
- `ideation/feasibility/feasibility-questions.md` (Q1–Q9)

## Assumptions & Open Questions

- [assumption] C-T8's ~1,000 changes per second is a total across tables [Q7].
- [assumption] The upper bound for "within minutes" onboarding is still open (intent-statement.md) and is set during requirements analysis.
