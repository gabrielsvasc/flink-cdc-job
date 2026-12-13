# Unit Test Instructions — u1-walking-skeleton

## Framework and setup

- **Test stack:** JUnit 5 with AssertJ and Mockito for unit tests (`*Test`, Surefire), and Testcontainers for integration tests (`*IT`, Failsafe).
- **Build image:** this machine has no Maven and its Java is 27, so every command runs through `scripts/mvn.sh`. It runs the pinned image `maven:3.9.9-eclipse-temurin-17` with the repository mounted and the Docker socket shared (Testcontainers).
- **Prerequisites:** Docker running, and Git Bash on Windows.
- **Test order** follows the Testing Contract (`custom`). The end-to-end check `scripts/verify.sh` is written first, then the code, then each layer's unit tests (plan Steps 3, 8–14).

## Commands (run from the workspace root, exactly as written)

1. Runner readiness. This works before any feature code exists:

   ```bash
   bash scripts/mvn.sh -B -pl cdc-common -am test -Dtest=ExitCodeTest -Dsurefire.failIfNoSpecifiedTests=false
   ```

2. This unit's unit tests (U1's components only):

   ```bash
   bash scripts/mvn.sh -B -pl cdc-common,cdc-control,cdc-job -am test -Dtest='MetadataParserTest,EntryChecksTest,SettingsTest,CdcLogTest,ExitCodeTest,CaptureControllerTest,PublicationAdminTest,ConnectClientTest,RegistryClientTest,FlinkClientTest,HealthWaiterTest,SmokeCheckTest,StartCommandOutcomeTest,ChangeRouterTest,AvroToRowDataTest,LakehouseTablesTest,EntryPlannerTest' -Dsurefire.failIfNoSpecifiedTests=false
   ```

3. This unit's integration tests (PostgreSQL through Testcontainers, with HTTP stubs):

   ```bash
   bash scripts/mvn.sh -B -pl cdc-control -am verify -DskipTests=false -Dtest=NoUnitTests -Dsurefire.failIfNoSpecifiedTests=false -Dit.test='PublicationAdminIT,SmokeCheckSourceIT,CaptureFlowIT' -Djacoco.skip=true
   ```

4. This unit's build checks (pins, ports, memory, secret scan):

   ```bash
   bash scripts/mvn.sh -B -pl cdc-buildcheck -am test -Dtest='PinCheckTest,PortCheckTest,MemoryCheckTest,SecretScanTest' -Dsurefire.failIfNoSpecifiedTests=false
   ```

5. The end-to-end check (Construction Verification Command). This needs the stack and about 10 GB of free memory:

   ```bash
   bash scripts/verify.sh
   ```

## Expected coverage targets

- **Line floor:** 80% line coverage over all project Java code, excluding generated and start-up/wiring code (`*Main`, `CdcJob`, `cli/*Command`). Build and Test checks this on the full suite with `bash scripts/mvn.sh -B verify`. The unit-scoped commands above do not judge it.
- **Per-component target:** a per-component goal of 80% for the components listed above, read from the aggregate JaCoCo report in `cdc-buildcheck/target/site/jacoco-aggregate/`.

## Mocking and stubbing

- **HTTP services** (Kafka Connect, the schema registry, the Flink REST interface, health endpoints) are stubbed with the JDK `com.sun.net.httpserver.HttpServer` on a random port. No mocking library is used for HTTP.
- **JDBC** in unit tests uses Mockito mocks of `Connection` and `PreparedStatement`. Real SQL is tested only in the `*IT` tests against `postgres:16.4`.
- **Iceberg** in unit tests uses `org.apache.iceberg.inmemory.InMemoryCatalog`.
- **The smoke check** uses fake `MarkerSource` and `LakehouseReader` interfaces, and a controllable clock so the deadline tests run fast.
- **Time:** the code takes `java.time.Clock`, which tests inject. No test sleeps for more than 100 ms.

## Test data

- All data is synthetic (BR7.4):
  - YAML samples are inline text blocks
  - Avro records are built with `GenericRecordBuilder` against small inline schemas
  - the integration tests run the repository's own `docker/postgres/init/` scripts, which seed generated rows
- Every integration test creates and drops what it uses, so tests do not depend on each other.
- Passwords in tests are generated at run time and never written to files.
