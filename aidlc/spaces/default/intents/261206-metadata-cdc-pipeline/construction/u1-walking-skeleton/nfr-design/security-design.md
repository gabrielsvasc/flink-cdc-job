# Security Design — u1-walking-skeleton

**Deployment shape:** a single-user demo on one local machine with synthetic data only. There are no end users, sessions or tenants, so login flows, CSRF/XSS protection and security headers do not apply. The design protects three things: secrets stay out of the repository and out of output, services stay on the machine, and each component holds only the database rights it needs.

## Database rights (NFR6.3)

The project relies on three PostgreSQL users plus the bootstrap superuser, which is used only by the database's init script.

| User | Used by | Rights | Never |
|---|---|---|---|
| `cdc_setup` | Control tool (`start`, `restart`), smoke check | Owns the `cdc_control` schema, the capture publication and the signal table. Creates the starter table. Adds tables to the publication (BR2.2). Inserts copy requests into the signal table. Writes and deletes the smoke check's marker row | Superuser rights |
| `cdc_capture` | The capture tool (Debezium on Kafka Connect) | `REPLICATION` login. `SELECT` on each captured table, granted by `cdc_setup` when the table is added. `INSERT` and `UPDATE` on the signal table, for the capture tool's copy watermarks | Owning or changing the publication; writing source tables |
| `cdc_checker` | Checker (U5), documented query | `SELECT` only | Any write |

**Publication design.** The publication lists its tables explicitly (`FOR TABLE ...`), never `FOR ALL TABLES`. The signal table is always in it, so the capture tool sees copy requests in the change stream. The capture tool runs with publication auto-creation off, so it cannot create or extend the publication itself.

**Copy-request flow (BR2.2):** the control tool, as `cdc_setup`, adds the table to the publication, grants `SELECT` to `cdc_capture`, then inserts a copy request into the signal table. The capture tool sees the request in the stream and copies the table in chunks.

## Secrets (NFR6.2, NFR6.4)

- **Where secrets live:**
  - every password and the MinIO keys come from environment variables
  - Docker Compose fills those variables from the untracked `.env`
  - the committed `.env.example` lists the names with `change-me` values
- **Repository checks:** `.env` is in `.gitignore`. A secret-scanning step in the Maven build fails when a committed file contains a credential pattern.
- **Masking output:**
  - our settings loader marks secret keys (`*_PASSWORD`, `*_SECRET_KEY`), and printing the effective settings shows `***` for them
  - the structured logger has no field for settings values
  - connection errors are logged without the connection string's password
- **Capture tool settings:** the Kafka Connect connector configuration takes its password from the worker's environment, through a config provider, so it is never stored in plain text in the connector's settings.

## Network exposure (NFR6.1)

- Every published port is written as `127.0.0.1:<host>:<container>`.
- Containers talk over one internal Compose network.
- A build check reads the Compose file and fails on a published port with no host address.
- No TLS is used inside the network. This is accepted for a local, synthetic, single-user demo (security-requirements.md).

## Input validation (NFR6.6)

- **Size limits:** the metadata file is read with a safe YAML loader with no custom types. The file is at most 1 MB, anchors expand at most 50 times, and nesting is at most 20 levels deep. A file over any limit is refused with exit code 2, naming the limit.
- **Contract check:** each entry is validated against C1 (BR1.1–BR1.5) before use.
- **Names and SQL:** table and column names are looked up in the source catalog (`information_schema`) before use. SQL uses bound parameters for values. Identifiers are quoted with the driver's identifier quoting only after the catalog lookup confirms them.

## Synthetic data (NFR6.5)

The starter table's seed rows come from a generator with a fixed seed, and the smoke check's marker row is generated. The repository holds no data files.

## Sources

- `construction/u1-walking-skeleton/nfr-requirements/security-requirements.md`, `tech-stack-decisions.md`
- `construction/u1-walking-skeleton/functional-design/functional-spec.md` (WF3, WF5)
- `inception/contract-design/contract-summary.md` (C1, C2)
- `construction/u1-walking-skeleton/nfr-design/nfr-design-questions.md` [Q1] [Q3] and the confirmed summary
- NFR Requirements review 1 (the Major point on capture rights), resolved by [Q1]

## Assumptions & Open Questions

- [assumption] The capture tool needs write access to the signal table for its copy watermarks, so `INSERT` and `UPDATE` are granted. This is confirmed against the pinned version in Code Generation; if it is not needed, the grant is dropped.
