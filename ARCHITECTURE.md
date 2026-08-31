# Architecture

Console2FX separates UI translation from reusable application and domain behavior. The original RPMS remains the baseline; the `demo/` module is an independent synthetic proof of concept.

```mermaid
flowchart TB
    UI[JavaFX role views/controllers] --> APP[Application services]
    CON[Console workflow adapter] --> APP
    APP --> DOM[Domain validation and alert rules]
    APP --> DATA[Repository interfaces]
    DATA --> MEM[Shared in-memory repositories]
```

## Layers

- **UI:** `MainApp`, login, Patient, Doctor, Appointment Manager, and Administrator controllers. Controllers translate clicks/forms into service calls and render results; they contain no SQL or duplicated alert rules.
- **Application:** `AuthenticationService`, `VitalsService`, `PatientMonitoringService`, and `AppointmentService` coordinate use cases and enforce role permissions.
- **Domain:** immutable records plus `VitalsValidationService` and `VitalsAlertService`. The eight alert predicates are traced to legacy `Vitals.java`.
- **Data:** repository interfaces with singleton in-memory implementations for the public demo. They are swappable boundaries, not a claim of production persistence.

## Shared cross-role state

```mermaid
sequenceDiagram
    participant P as Patient
    participant S as Shared services/repositories
    participant M as Manager
    participant D as Doctor
    participant A as Admin
    P->>S: save vitals and request appointment
    M->>S: read request, confirm, assign doctor
    D->>S: read same vitals, alert, appointment
    A->>S: read confirmed appointment system-wide
```

The same JVM state is visible across sessions: Alice's vitals update is read by the doctor; her request is read by the manager; confirmation is read by the doctor, administrator, and Alice on the next login. Console and JavaFX adapters call the same services.

## Before and after

The legacy application combines role dashboards, database calls, console redirection, validation, threading, and CSV operations in a 3,332-line `MainController`, with a 1,210-line `DatabaseManager` called directly by many classes. Console2FX introduces explicit service/repository boundaries and migrates a bounded workflow with deterministic verification before expanding scope.
