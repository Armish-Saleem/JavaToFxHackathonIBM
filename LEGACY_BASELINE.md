# Legacy Baseline

## What already existed

The RPMS was a pre-existing database-backed Java console application. It included authentication and signup, four role-specific dashboards, appointments, vitals, alerts, prescriptions, feedback, reports, messaging/chat, panic handling, CSV flows, and reminder integrations. The metadata map records 38 user-facing workflows, 62 business rules, and 15 database tables.

The four roles are interconnected rather than decorative screens:

- Patient: 15 actions, including vitals, appointments, history, messaging, panic, and profile updates.
- Doctor: 12 actions, including assigned patients, vitals/alerts, appointments, feedback, prescriptions, reports, and messages.
- Appointment Manager: 6 actions, including request review, confirmation, cancellation, and directory views.
- Administrator: 5 actions, including patient/doctor removal and system-wide views.

## Migration risk evidence

- `src/Authentication/MainController.java`: 3,332 lines; mixes all four dashboards, direct database work, console `System.in`/`System.out` redirection, validation, threading, and CSV handling.
- `src/Authentication/DatabaseManager.java`: 1,210 lines; direct database coupling across many classes.
- Legacy NetBeans configuration is machine-specific and the original external integrations require credentials not suitable for a public demo.

These facts explain why “convert every screen to FXML” is not a safe migration strategy. A change in one workflow can affect shared state, persistence, and another role's dashboard.

## What was intentionally preserved

The legacy `src/` tree was not modified. Known inconsistencies—blood-sugar threshold disagreement in the notification path and switch fall-through in patient/doctor menus—are documented in the migration coverage file instead of being silently changed.
