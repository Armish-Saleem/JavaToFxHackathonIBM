# Problem and Solution

## Judge-facing statement (377 words)

Students and junior Java developers can build complete console applications before they learn GUI architecture. Their authentication, database access, appointments, messaging, vitals, alerts, and business rules may work correctly, but migrating that system to JavaFX is not a syntax conversion. Console code is sequential; JavaFX is event-driven. A change in one screen can affect services, persistence, validation, and several role dashboards. Generic AI assistance often sees only the files in the current prompt, so the developer repeatedly re-explains the system and risks guessed dependencies, duplicate logic, inconsistent database behavior, and regressions.

Console2FX is a metadata-guided IBM Bob workflow for migrating an interconnected Java console application into a maintainable JavaFX architecture one verified workflow at a time. Our case study is a pre-existing, MySQL-backed Remote Patient Monitoring System with four connected roles: Patient, Doctor, Appointment Manager, and Administrator. Bob mapped 32 Java/FXML files, 38 user-facing workflows, 62 business rules, 15 database tables, 15 files with direct database access, five coupling hotspots, and eight high/critical-risk files. The analysis exposed the real migration challenge: a 3,332-line MainController mixed four dashboards, database calls, console input/output redirection, threading, CSV handling, validation, and business logic.

Bob converted that knowledge into reusable artifacts: a compact project context, structured metadata inventory, workflow map, migration coverage matrix, and repeatable playbook. Each migration task then reads the map, opens only relevant legacy methods, defines a parity contract, extracts shared services, creates thin JavaFX and console adapters, runs tests, fixes failures, and updates coverage.

The hackathon proof of concept verifies one representative four-role slice rather than claiming all 38 workflows are finished. Alice records alert vitals and requests an appointment; the Appointment Manager confirms it and assigns a doctor; that doctor sees the same updated vitals, alert, and appointment; the Administrator sees the confirmed appointment system-wide; and Alice sees the confirmed status. All interfaces share the same application services and in-memory repository state. The public demo uses fictional accounts and no real database, credentials, email, Twilio, cloud services, or personal data.

Fifty-five deterministic tests pass, alongside compilation, console-flow, packaging, resource-path, and manual desktop JavaFX verification. Console2FX is differentiated from “generate a GUI” prompting because it preserves codebase context, traces behavior, isolates shared logic, and creates an auditable path for migrating the remaining workflows safely.

**Exact word count:** 377

## Scope clarification

RPMS is the pre-existing case study. Console2FX, the Bob-assisted metadata artifacts, shared-service architecture, JavaFX proof of concept, tests, and documentation are the hackathon work. The public claim is one verified multi-role migration slice—not a completed migration of all 38 RPMS workflows.
