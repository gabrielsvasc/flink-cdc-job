# CI/CD Pipeline — u1-walking-skeleton

## Continuous integration (GitHub Actions)

The workflow is `.github/workflows/build.yml`. It runs on every push and on pull requests to `master`, on an `ubuntu` runner with Java 17. It runs one Maven command (`mvn -B verify`), which goes through these stages in order:

| Order | Stage | Gate |
|---|---|---|
| 1 | Formatter check | Fails on any file not formatted (NFR7.1) |
| 2 | Checkstyle | Fails on any violation (NFR7.2) |
| 3 | Pin check | Fails on a `latest` or untagged image in `compose.yaml`, or on a version range or missing version in the POMs (NFR8.3) |
| 4 | Port and memory check | Fails on a port without `127.0.0.1`, on a service without `mem_limit`, or on limits over 12 GB (NFR6.1, NFR5.1) |
| 5 | Secret scan | Fails on a credential pattern in tracked files (NFR6.2) |
| 6 | Unit tests | All pass |
| 7 | Integration tests | Run against single PostgreSQL and Kafka containers started by the tests. All pass |
| 8 | Coverage | JaCoCo line coverage of at least 80%, excluding generated and wiring code (NFR7.3) |

Secrets in CI: none are needed. Test containers use throwaway passwords generated at run time, never stored in the repository.

## Full-stack check (local, before merge)

The full-stack check is not run in CI (Q2).

- **What it does:** `bash scripts/verify.sh` starts the stack, runs `cdc-control start`, runs the smoke check (insert, update, delete), reads the out-of-memory flags, then stops the stack.
- **When:** it is run locally on the branch before merging, and its pass line is pasted into the pull request.
- **Why:** this is the Construction Verification Command.

## Landing

- Changes land on `master` as a squash merge, once CI is green and the local `verify.sh` has passed (team.md).
- There is no second human reviewer.

## Deployment (manual, local)

1. Check out `master`, or a tag.
2. Run `bash scripts/up.sh`. It builds the jars and our Flink image, then runs `docker compose up -d` and waits for health checks.
3. Run `docker compose run --rm tools cdc-control start` (or `restart`), then `docker compose run --rm tools smoke`. The deployment counts only when the smoke check passes (team.md).

**Strategy:** recreate in place. One local environment needs no blue-green or canary deployment.

## Rollback

1. Check out the previous tag.
2. Run `bash scripts/up.sh` again. Add `--reset` to also remove the volumes, which is safe because the data is synthetic.
3. Run `docker compose run --rm tools cdc-control start`.

## Releases

Git tags on `master` (for example `v0.1.0`) mark demo milestones. There are no release branches and no artifact registry. Images are built locally from the tag.

## Sources

- `aidlc/spaces/default/memory/team.md` (Way of Working, Testing Posture, Deployment, Code Style)
- `construction/u1-walking-skeleton/nfr-requirements/tech-stack-decisions.md` (NFR7.x, NFR8.x)
- `construction/u1-walking-skeleton/nfr-design/security-design.md`, `scalability-design.md`
- `construction/u1-walking-skeleton/infrastructure-design/infrastructure-design-questions.md` [Q2] and the confirmed summary

## Assumptions & Open Questions

- [assumption] The pin, port, memory and secret checks run as Maven build steps (a plugin or a small test reading the files), chosen in Code Generation.
