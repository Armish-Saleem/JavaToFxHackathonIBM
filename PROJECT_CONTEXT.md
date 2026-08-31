# PROJECT_CONTEXT.md — Remote Patient Monitoring System (RPMS)
> Reusable context for Bob migration tasks. Read this first before any migration sub-task.

---

## Application Purpose
A Java OOP **Remote Patient Monitoring System** (RPMS). Patients upload vital signs; assigned doctors monitor them, write prescriptions, provide feedback, and generate reports. An Appointment Manager mediates appointment booking; an Administrator manages user accounts. The system also sends email (Jakarta Mail / Gmail SMTP) and SMS (Twilio) reminders when appointments are confirmed.

---

## Architecture

```
JavaApplication24 (console entry)  ──►  MainMenu ──► Authentication (singleton)
                                                       └─► Dashboard per role (Patient / Doctor / AppointmentManager / Administrator)
                                                               └─► DatabaseManager (direct JDBC, MySQL)

MainFX (JavaFX entry)  ──►  MainLayout.fxml  ──►  MainController (3 332-line god-class)
                                                       └─► DatabaseManager (same JDBC)
```

- **No service layer**: every dashboard class and MainController calls `DatabaseManager` directly.
- **Console I/O baked into domain**: `Vitals.setVitals()`, `Prescription.setPrescription()`, `Report.generateReport()`, `Feedback.setFeedback()`, `Appointment.setAppointment()` all contain `Scanner` reads and `System.out` writes.
- **Static mutable globals**: `User.users`, `User.doctors`, `User.patients` are static `ArrayList`s used for in-memory caching. `AppointmentManager.confirmAppt()` reloads them from the DB.
- **MainController** redirects `System.in`/`System.out` to capture console output and display it in JavaFX `TextFlow` widgets — a fragile console-IO-redirect pattern.

---

## Packages and Important Files

| File | Role |
|------|------|
| `src/JavaApplication24.java` | Console entry point |
| `src/Authentication/MainMenu.java` | Top-level console menu (sign-up / log-in / exit) |
| `src/Authentication/Authentication.java` | Singleton; `signUp()`, `logIn()`, `logInWithGui()` |
| `src/Authentication/DatabaseManager.java` | All JDBC operations (~1 100 lines) |
| `src/Authentication/User.java` | Base user entity; static global lists |
| `src/Authentication/Patient.java` | Patient entity + all patient console workflows |
| `src/Authentication/Doctor.java` | Doctor entity + all doctor console workflows |
| `src/Authentication/Administrator.java` | Admin entity + console workflows |
| `src/Authentication/AppointmentManager.java` | Appt-manager entity + console workflows |
| `src/Authentication/Vitals.java` | Vitals entity; 8 abnormality predicates; console `setVitals()` |
| `src/Authentication/Appointment.java` | Appointment entity; `setAppointment()` (console I/O + DB) |
| `src/Authentication/AppointmentRequest.java` | Request entity; `setAppointmentRequest()` |
| `src/Authentication/Prescription.java` | Prescription entity; `setPrescription()` (console I/O + DB) |
| `src/Authentication/Feedback.java` | Feedback entity; `setFeedback()` (console I/O + DB) |
| `src/Authentication/Report.java` | Report entity; `generateReport()` (console I/O + DB) |
| `src/Authentication/ReminderService.java` | `EmailReminders`, `SMSReminders` (Jakarta Mail + Twilio) |
| `src/Authentication/EmergencyAlertSystem.java` | Abstract base; `NotificationService`, `PanicButton` subclasses |
| `src/Authentication/ChatServer.java` | `ChatwithDoc`, `ChatwithPat`, `VideoChat` (DB-backed messaging) |
| `src/Authentication/MainFX.java` | JavaFX `Application`; loads `MainLayout.fxml` |
| `src/Authentication/MainController.java` | 3 332-line JavaFX god-class (all four role dashboards) |
| `src/Authentication/MainLayout.fxml` | Single FXML for all four role dashboards (StackPane switching) |

---

## Entry Points

| Mode | Entry point |
|------|------------|
| Console | `JavaApplication24.main()` → `MainMenu.showMainMenu()` |
| JavaFX  | `MainFX.main()` → `MainFX.start()` → loads `MainLayout.fxml` / `MainController` |

---

## User Roles
| Role | Email constraint | Capabilities |
|------|-----------------|-------------|
| `patient` | any valid email | Upload vitals, view appointments/doctors/vitals/feedbacks/prescriptions/reports/notifications, panic button, chat, video-call request, request appointment, update age |
| `doctor` | any valid email | View patients, appointments, write prescription, provide feedback, generate report, text patient, view patient history, view panic alerts, view alarming vitals, notifications |
| `administrator` | `admin_RPMSproject@gmail.com` only | Remove patients/doctors, view all patients/doctors/appointments |
| `appointment manager` | `apptManager_RPMSproject@gmail.com` only | View/confirm/cancel appointments, view patients/doctors |

---

## Business Rules
1. **Vitals abnormality** (8 rules, all in `Vitals.java` lines 66–79; mirrored faithfully in `demo/VitalsAlertService.java`):
   - Temperature: < 95 °F or > 103 °F
   - Systolic BP: < 90 or > 180 mmHg; Diastolic BP: < 60 or > 120 mmHg
   - Heart Rate: < 50 or > 120 bpm
   - Respiratory Rate: < 10 or > 24 breaths/min
   - Oxygen Saturation: < 92 %
   - Blood Sugar: < 60 or > 200 mg/dL
   - BMI: < 16 or > 40 (height in feet × 0.3048 to convert to metres)
   - Allergies: count > 3 OR list contains "anaphylaxis" or "drug"
2. **Password policy**: min 6 chars, upper, lower, and one symbol from `%!@#$%^&*(),.?":{}|<>`.
3. **Phone format**: `+92` followed by exactly 10 digits.
4. **Age range**: 1–110.
5. **Gender**: "male" or "female" only.
6. **Admin/ApptManager email lock**: hard-coded allowed emails.
7. **Appointment flow**: Patient requests → status "Pending" in `appointment_request` → AppointmentManager confirms → status "Confirmed", inserted into `appointment` table, email + SMS sent.
8. **Vitals prerequisite for appointment**: patient must have at least one vitals record before requesting an appointment.
9. **Patient-Doctor assignment**: stored in `patient_doctor` join table (`INSERT IGNORE`).
10. **Report follow-up date**: auto-set to `now + 15 days`.
11. **Alarming vitals query**: `getAlarmingVitals()` queries the DB using the same 8 thresholds.

---

## External Dependencies
| Dependency | Purpose | Credential env vars |
|-----------|---------|-------------------|
| MySQL JDBC | Persistence | `RPMS_DB_URL`, `RPMS_DB_USER`, `RPMS_DB_PASSWORD` |
| Jakarta Mail (Gmail SMTP) | Email reminders | `RPMS_EMAIL_USER`, `RPMS_EMAIL_PASSWORD` |
| Twilio | SMS reminders | `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_PHONE_NUMBER` |
| JavaFX 17 | Legacy GUI | (NetBeans library paths — machine-specific) |
| JavaFX 24.0.1 | Demo GUI | Maven dependency in `demo/pom.xml` |

---

## Build Requirements
| Module | Build system | Java version |
|--------|-------------|-------------|
| `src/` (legacy) | NetBeans Ant (`build.xml`) | Java 17+ (JavaFX 17) |
| `demo/` | Maven (`demo/pom.xml`) | Java 23 |

Legacy build has **no automated tests**. Demo has JUnit 5 tests (`mvn test`).

---

## Major Coupling Problems
1. **Console I/O inside domain objects**: `Vitals.setVitals()`, `Prescription.setPrescription()`, `Report.generateReport()`, `Feedback.setFeedback()` contain `Scanner` + `System.out`. These cannot be unit-tested or reused in GUI contexts without stream redirection hacks.
2. **DatabaseManager called directly everywhere**: Patient, Doctor, Appointment, AppointmentRequest, Prescription, Feedback, Report, ChatServer, EmergencyAlertSystem — all instantiate `DatabaseManager` and call `connect()`/`disconnect()` inline.
3. **MainController god-class**: 3 332 lines mixing JavaFX event handlers, DB calls, `System.in`/`System.out` redirection, background thread management (ExecutorService), CSV handling, and business-logic duplication.
4. **Static global state**: `User.users/doctors/patients` mutated from multiple classes.
5. **Switch-fall-through bug in Patient.showDashboard()**: `switch(choice)` has no `break` statements between cases, so case 1 falls through to all subsequent cases.
6. **Appointment.setAppointment()** searches `User.doctors` static list (may be stale) instead of querying DB.
7. **No transaction boundary for appointment confirmation**: `AppointmentManager.confirmAppt()` saves appointment and updates request status in separate DB calls.

---

## Safe Migration Constraints
- **Do not modify** any file under `src/` in migration tasks (read-only reference).
- **Preserve** all 8 vitals abnormality thresholds exactly as specified in `Vitals.java` lines 66–79. The `demo/VitalsAlertService.java` is the canonical clean implementation.
- **Do not call** real email, SMS, or cloud services. Use stub/no-op implementations.
- **Do not expose** credential values. All credentials use environment variables.
- **Separate** UI, business logic, and data access in any new JavaFX screen.
- **Use** `demo/poc.domain.*` and `demo/poc.data.*` patterns as the template for new slices.
- Legacy `DatabaseManager` may be wrapped but not replaced in one step — it is too large.
- `MainController` must be decomposed one workflow/screen at a time; never edit it wholesale.
