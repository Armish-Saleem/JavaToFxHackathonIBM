# Three-Minute Demo Script

Target runtime: **2:58**. Keep at least 90 seconds on the working solution (1:05–2:35).

| Time | Screen direction | Narration |
|---|---|---|
| 0:00–0:20 | Original RPMS menu and role screenshots | “This was my pre-existing database-backed RPMS. It already had four connected roles and many working workflows, but I lacked the JavaFX architecture to migrate it safely.” |
| 0:20–0:40 | 3,332-line `MainController`, metadata counts | “Console code is sequential and tightly coupled. Generic AI can lose cross-file context, guess dependencies, duplicate logic, and break another dashboard.” |
| 0:40–1:05 | Bob summary, `PROJECT_CONTEXT`, workflow map, coverage, playbook | “Console2FX uses Bob to analyse once, store a reusable project map, select a workflow, extract shared services, build thin adapters, and verify parity.” |
| 1:05–1:25 | JavaFX login; sign in as Alice | “Now I will run the verified slice with synthetic in-memory accounts.” |
| 1:25–1:45 | Patient dashboard; load/save alert sample | “Alice saves the deterministic sample: Temperature 105, oxygen 89. The shared service evaluates all eight canonical rules and shows exactly Temperature and Oxygen.” |
| 1:45–2:00 | Submit appointment request; logout | “Alice submits a request. It starts clean as REQ001.” |
| 2:00–2:15 | Manager login; select and confirm | “The Appointment Manager sees the request, assigns Dr. Jordan, and confirms APPT100.” |
| 2:15–2:35 | Doctor, then Administrator, then Alice | “The Doctor sees the same alert and appointment. The Administrator sees the same confirmed appointment system-wide. Alice sees Confirmed status on return.” |
| 2:35–2:52 | 55-test output, package, Bob consumption screenshot | “Fifty-five deterministic tests pass, with compile, console, package, resource, and desktop verification. Bob’s task summary is retained in the repository.” |
| 2:52–2:58 | Coverage matrix / closing slide | “We do not claim all 38 workflows are migrated. Bob mapped the whole system and helped establish one verified, repeatable path for migrating the rest safely.” |

Before publishing, make sure the live run starts empty and the on-screen alert sample matches the exact values stated above.
