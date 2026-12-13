# Entities — u1-walking-skeleton

The entity model for the walking skeleton. Entities come from the component catalogue (`components.md`) and the contracts (`contract-summary.md` C1, C3, C4, C5, C7), cut down to what one table end to end needs. The registration records (C2), the full check report, the generator profile and freshness samples belong to later units.

```yaml
entities:
  - name: MetadataFile
    owner: MetadataCatalog
    description: The parsed metadata file (C1). Read once at job start and at each control command.
    attributes:
      - { name: version, type: integer, required: true, allowed: [1] }
      - { name: path, type: text, required: true, constraints: "from setting CDC_METADATA_FILE; default config/tables.yaml" }
      - { name: entries, type: list<TableEntry>, required: true, min: 0 }
    constraints:
      - "entry names are unique within the file"
      - "target identifiers (namespace + table) are unique within the file"
    relationships:
      - { to: TableEntry, cardinality: "1..*", direction: "MetadataFile contains TableEntry" }

  - name: TableEntry
    owner: MetadataCatalog
    description: One table to replicate, as written by the data engineer.
    attributes:
      - { name: name, type: text, required: true, unique: true, constraints: "lowercase letter first, then lowercase letters, digits or underscore; 1-63 characters" }
      - { name: sourceSchema, type: text, required: true }
      - { name: sourceTable, type: text, required: true }
      - { name: targetNamespace, type: text, required: true }
      - { name: targetTable, type: text, required: true }
      - { name: partitioning, type: list<PartitionField>, required: false, default: "empty (unpartitioned)" }
      - { name: validity, type: enum, required: true, allowed: [valid, refused], default: valid }
      - { name: refusalReason, type: text, required: false, constraints: "set only when validity = refused" }
    constraints:
      - "no keys other than the ones above are allowed at any level"
    relationships:
      - { to: PartitionField, cardinality: "0..*", direction: "TableEntry has PartitionField" }
      - { to: LakehouseTableSpec, cardinality: "1", direction: "a valid TableEntry derives one LakehouseTableSpec" }

  - name: PartitionField
    owner: MetadataCatalog
    kind: value object
    description: One partition rule of an entry.
    attributes:
      - { name: column, type: text, required: true, constraints: "must be a primary-key column of the source table" }
      - { name: transform, type: enum, required: true, allowed: [identity, day, month, year, bucket] }
      - { name: buckets, type: integer, required: false, min: 2, constraints: "required when transform = bucket, absent otherwise" }

  - name: CapturedTableSet
    owner: CaptureController
    description: The source tables the change-capture tool currently captures, read from the tool's configuration. It is the only record U1 keeps of what is already captured (Q2).
    attributes:
      - { name: tables, type: "set<schema.table>", required: true, min: 0 }

  - name: CaptureRequest
    owner: CaptureController
    description: A request to start capturing a new table and copy its existing rows (Q1).
    attributes:
      - { name: entryName, type: text, required: true, references: TableEntry.name }
      - { name: sourceTable, type: "schema.table", required: true }
      - { name: requestedAt, type: timestamp with zone, required: true }
      - { name: status, type: enum, required: true, allowed: [requested, copying, schemaReady, timedOut], default: requested }

  - name: TableSchemaSnapshot
    owner: ChangeRouter
    description: A table's columns and types as read from its latest value schema in the registry (C4).
    attributes:
      - { name: sourceTable, type: "schema.table", required: true }
      - { name: columns, type: "list<{name, logicalType, nullable}>", required: true, min: 1 }
      - { name: primaryKey, type: list<text>, required: true, min: 1 }
      - { name: schemaVersion, type: integer, required: true, min: 1 }

  - name: ChangeRecord
    owner: ChangeRouter
    kind: value object
    description: One change event read from a table's topic (C3).
    attributes:
      - { name: sourceTable, type: "schema.table", required: true }
      - { name: operation, type: enum, required: true, allowed: [create, update, delete, read] }
      - { name: key, type: "map<column, value>", required: true }
      - { name: before, type: "map<column, value>", required: false, constraints: "present for delete; holds the key columns under the default replica identity" }
      - { name: after, type: "map<column, value>", required: false, constraints: "absent for delete" }
      - { name: sourceChangeTime, type: "timestamp with zone (microseconds)", required: true, constraints: "commit time in the source; read time for operation = read" }
      - { name: logPosition, type: integer, required: true, constraints: "orders changes for one key" }

  - name: LakehouseTableSpec
    owner: LakehouseWriter
    description: The lakehouse table an entry writes to (C5).
    attributes:
      - { name: identifier, type: "namespace.table", required: true, unique: true }
      - { name: columns, type: "list<{name, logicalType, nullable}>", required: true, constraints: "every source column plus _cdc_source_ts and _cdc_written_ts" }
      - { name: identifierFields, type: list<text>, required: true, constraints: "equals the source primary key" }
      - { name: partitionSpec, type: list<PartitionField>, required: false, default: "unpartitioned" }
      - { name: commitInterval, type: duration, required: true, default: "10 seconds" }
      - { name: contractVersion, type: integer, required: true, allowed: [1] }

  - name: SmokeCheckResult
    owner: ConsistencyChecker
    description: The outcome of the start command's smoke check (a minimal single-key comparison, US5.1).
    attributes:
      - { name: markerKey, type: text, required: true, constraints: "unique per run; synthetic" }
      - { name: insertSeen, type: boolean, required: true }
      - { name: deleteSeen, type: boolean, required: true }
      - { name: elapsed, type: duration, required: true, max: "2 minutes per phase" }
      - { name: result, type: enum, required: true, allowed: [pass, fail] }

  - name: RuntimeSettings
    owner: OperationsCommands
    description: The settings every tool and the job read at start (Q5).
    attributes:
      - { name: name, type: text, required: true, constraints: "an environment variable name, prefix CDC_" }
      - { name: value, type: text, required: true }
      - { name: source, type: enum, required: true, allowed: [environment, envFile, default] }
      - { name: secret, type: boolean, required: true, constraints: "secret values have no default and are never logged" }
```

## Summary

| Entity | Owner | Role in the skeleton |
|---|---|---|
| MetadataFile, TableEntry, PartitionField | MetadataCatalog | What the data engineer writes and what is valid |
| CapturedTableSet, CaptureRequest | CaptureController | What is already captured, and the copy of a new table |
| TableSchemaSnapshot, ChangeRecord | ChangeRouter | A table's shape from the registry, and each change event |
| LakehouseTableSpec | LakehouseWriter | The target table, its key, partitions and change-time columns |
| SmokeCheckResult | ConsistencyChecker | Proof that one inserted and deleted row made it through |
| RuntimeSettings | OperationsCommands | Settings and passwords, from the environment only |

## Sources

- `inception/domain-design/components.md` (entities per component)
- `inception/contract-design/contract-summary.md` (C1, C3, C4, C5, C7)
- `inception/units-generation/unit-of-work.md` (U1 responsibilities)
- `construction/u1-walking-skeleton/functional-design/functional-design-questions.md` [Q1] [Q2] [Q3] [Q4] [Q5]

## Assumptions & Open Questions

- [assumption] Under the default replica identity, a delete's `before` holds the key columns only, which is all the skeleton needs.
