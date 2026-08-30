# Console2FX

**Console2FX is an IBM Bob-assisted, metadata-guided workflow for moving a working, interconnected Java console system to maintainable JavaFX one verified workflow at a time.**

## The developer problem

The pre-existing Remote Patient Monitoring System (RPMS) was a database-backed Java application with four connected roles: Patient, Doctor, Appointment Manager, and Administrator. Its mapped scale is 38 user-facing workflows, 62 business rules, and 15 database tables. A student can make this kind of console logic work while still having little JavaFX architecture experience.

Console-to-GUI migration is not a syntax conversion. Console code is sequential and often couples `Scanner`, `System.out`, database calls, validation, and role menus. JavaFX is event-driven and adds FXML views, controllers, scene navigation, state ownership, and thread/lifecycle concerns. The original `MainController.java` is 3,332 lines and `DatabaseManager.java` is 1,210 lines. Generic file-by-file AI assistance can lose cross-file context, guess dependencies, duplicate logic, and break behavior that already works.

## Console2FX solution

Bob first creates a reusable map of the project: responsibilities, methods, calls, database operations, rules, risks, and workflows. That map is stored in [`migration/`](migration/). A bounded workflow is then selected, given a behavioral-parity contract, separated into shared services, implemented through thin JavaFX and console adapters, tested, launched, debugged, and recorded in the coverage matrix.

This is a migration method, not a claim that the complete RPMS was rewritten during the hackathon.

## Verified proof of concept

The independent `demo/` module demonstrates a four-role shared-state slice using fictional in-memory data:

Patient login → save normal/alert vitals → canonical eight-rule evaluation → appointment request → Manager confirmation and doctor assignment → Doctor sees the same vitals/alert and appointment → Administrator sees the confirmed appointment → Patient sees confirmed status.

The JavaFX UI and console workflow call the same application/domain services and repository state. The demo has no MySQL connection, network service, email, Twilio, or real personal data. **55 deterministic JUnit tests pass.**

The coverage matrix is explicit: **13 Verified + 1 Migrated + 22 Partially Migrated + 2 Legacy Only = 38 workflows.** The remaining workflows are mapped for future migration; they are not presented as complete.

## Run it

Prerequisites: JDK 23+, Maven 3.8+, and a desktop display for JavaFX. On the verified Windows setup, Maven is bundled with NetBeans 24:

```powershell
$env:JAVA_HOME = "C:\Program Files\Java\jdk-23"
$mvn = "C:\Program Files\NetBeans-24\netbeans\java\maven\bin\mvn.cmd"

& $mvn -f demo\pom.xml test
& $mvn -f demo\pom.xml exec:java
& $mvn -f demo\pom.xml package
& $mvn -f demo\pom.xml javafx:run
```

The JavaFX launcher opens the login screen. Synthetic demo accounts and the full eight-step sequence are documented in [`demo/README.md`](demo/README.md).

## Repository map

- `src/` — pre-existing sanitized RPMS case study; unchanged by the hackathon.
- `demo/` — independent Maven JavaFX proof of concept, shared services, tests, and console adapter.
- `migration/` — reusable project context, structured metadata, workflow map, coverage, and playbook.
- `docs/` — judge-facing problem, Bob usage, architecture, baseline, decisions, verification, and video script.
- `bob_sessions/` — real Bob task-summary/consumption screenshots and visual demo evidence.

## Evidence

- [Bob final task summary](bob_sessions/03-workflow-final-summary.png)
- [Bob task consumption summary](bob_sessions/04-workflow-consumption.png)
- [Demo evidence and screenshot index](bob_sessions/README.md)
- [Original-to-JavaFX baseline](docs/LEGACY_BASELINE.md)
- [Verification record](docs/VERIFICATION.md)

## Security and scope boundary

The public demo uses synthetic in-memory accounts only. The passwords shown in `demo/README.md` are disposable proof-of-concept fixtures, not production credentials. The original `src/` application remains database-backed and is deliberately not connected to the demo.

The eight alert predicates are traced to legacy `Vitals.java`; this project does not claim clinical correctness. Legacy inconsistencies are documented in [`migration/MIGRATION_COVERAGE.md`](migration/MIGRATION_COVERAGE.md) and were not silently changed. Email/SMS reminders, signup, persistent storage, and the complete 38-workflow JavaFX migration remain outside the verified slice.

## Documentation

- [Problem and solution](docs/PROBLEM_AND_SOLUTION.md)
- [IBM Bob usage](docs/IBM_BOB_USAGE.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Legacy baseline](docs/LEGACY_BASELINE.md)
- [Challenges and decisions](docs/CHALLENGES_AND_DECISIONS.md)
- [Verification](docs/VERIFICATION.md)
- [Video script](docs/DEMO_SCRIPT.md)
