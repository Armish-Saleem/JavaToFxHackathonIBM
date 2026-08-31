# MIGRATION_COVERAGE.md — RPMS Workflow Coverage Matrix

This is the honest coverage record for the independent `demo/` proof of concept.
The legacy `src/` RPMS remains unchanged and separate. A workflow is **Verified**
only when the clean demo path has deterministic automated coverage; **Migrated**
means a clean equivalent exists but its display path has no dedicated test;
**Partially Migrated** means the legacy JavaFX/console-redirect path remains;
**Legacy Only** means no clean demo equivalent exists.

| WF-ID | Workflow | Status | Demo coverage | Notes / traceability |
|---|---|---|---|---|
| WF-01 | Application Start / Main Menu | Partially Migrated | No | Legacy `MainController.showMainMenu()` only. |
| WF-02 | Sign Up | Partially Migrated | No | Legacy signup validation remains; no self-registration in the synthetic demo. |
| WF-03 | Log In | **Verified** | Yes | `AuthenticationService` and `LoginView.fxml`; patient, doctor, manager, admin login and failure cases are tested. |
| WF-04 | Patient — Upload Vitals | **Verified** | Yes | `VitalsValidationService` + `VitalsService`, form validation and save tests. |
| WF-05 | Patient — View Vitals | **Verified** | Yes | Patient dashboard refreshes current values immediately after save. |
| WF-06 | Patient — Request Appointment | **Verified** | Yes | `AppointmentService.submitRequest()` and patient request form; vitals prerequisite tested. |
| WF-07 | Patient — View Appointments | **Verified** | Yes | Patient appointment list shows pending/confirmed state; service tests cover access. |
| WF-08 | Patient — View Assigned Doctors | Partially Migrated | No | Legacy path only. |
| WF-09 | Patient — View Feedbacks | Partially Migrated | No | Legacy path only. |
| WF-10 | Patient — View Prescriptions | Partially Migrated | No | Legacy path only. |
| WF-11 | Patient — View Medical History | Partially Migrated | No | Legacy path and CSV handling only. |
| WF-12 | Patient — View Notifications | Partially Migrated | No | Legacy path only. |
| WF-13 | Patient — Press Panic Button | Partially Migrated | No | Legacy path only. |
| WF-14 | Patient — Request Video Call | Partially Migrated | No | Legacy path/stub only. |
| WF-15 | Patient — Chat with Doctor | Partially Migrated | No | Legacy console-I/O path only. |
| WF-16 | Patient — Update Age | Partially Migrated | No | Legacy path only. |
| WF-17 | Doctor — View Assigned Patients | **Verified** | Yes | Doctor view reads all four synthetic patients from shared `PatientMonitoringService` state. |
| WF-18 | Doctor — View Appointments | **Verified** | Yes | Doctor confirmed-appointments list uses `AppointmentService`; access tests included. |
| WF-19 | Doctor — Provide Feedback | Partially Migrated | No | Legacy JavaFX dialogs/direct DB path; no clean demo workflow. |
| WF-20 | Doctor — Write Prescription | Partially Migrated | No | Legacy JavaFX dialogs/direct DB path; no clean demo workflow. |
| WF-21 | Doctor — Generate Report | Partially Migrated | No | Legacy report/CSV path only. |
| WF-22 | Doctor — View Notifications | Partially Migrated | No | Legacy path only. |
| WF-23 | Doctor — Text Patient | Partially Migrated | No | Legacy console-I/O path only. |
| WF-24 | Doctor — View Patient Medical History | Partially Migrated | No | Legacy direct DB path only. |
| WF-25 | Doctor — View Panic Alerts | Partially Migrated | No | Legacy direct DB path only. |
| WF-26 | Doctor — View Alarming Vitals | **Verified** | Yes | Doctor alert banner delegates to the same eight-rule `VitalsAlertService`; 11 tests cover predicates and boundaries. |
| WF-27 | Appointment Manager — View Requests | **Verified** | Yes | `AppointmentService.getPendingRequests()` and manager list; role enforcement tested. |
| WF-28 | Appointment Manager — Confirm Appointment | **Verified** | Yes | Manager assigns doctor/date/time and confirms; deterministic service tests. Email/SMS calls are intentionally absent in the public demo. |
| WF-29 | Appointment Manager — Cancel Appointment | Partially Migrated | No | Legacy path only. |
| WF-30 | Appointment Manager — View Confirmed Appointments | **Migrated** | Yes | Clean manager list reads the shared in-memory repository and works, but the display path does not call a session-scoped service method and has no dedicated deterministic test; therefore not promoted to Verified. |
| WF-31 | Appointment Manager — Show All Patients/Doctors | Partially Migrated | No | Legacy path only. |
| WF-32 | Administrator — Remove Patient | Partially Migrated | No | Legacy path only. |
| WF-33 | Administrator — Remove Doctor | Partially Migrated | No | Legacy path only. |
| WF-34 | Administrator — Show All Patients/Doctors/Appointments | **Verified** | Yes | Admin appointment view uses `AppointmentService.getAllAppointments()`; role access tested. |
| WF-35 | Reminder Notification (email + SMS) | Legacy Only | No | Real SMTP/Twilio integrations are intentionally not used in the public demo. |
| WF-36 | Vitals Alert / NotificationService | Legacy Only | No | Legacy notification trigger remains coupled to `DatabaseManager` and has the blood-sugar `>120` inconsistency. The demo separately and cleanly verifies only the eight canonical evaluation predicates from `Vitals.java` (`VitalsAlertService`); it does not claim notification-pipeline migration. |
| WF-37 | Logout | **Verified** | Yes | All four demo controllers return to `LoginView.fxml`; navigation is covered by the running workflow. |
| WF-38 | Demo Vertical Slice | **Verified** | Yes | Complete shared-state Patient → Manager → Doctor → Administrator → Patient demonstration; synthetic data only. |

## Totals

| Status | Count |
|---|---:|
| **Verified** | **13** |
| **Migrated** | **1** |
| **Partially Migrated** | **22** |
| **Legacy Only** | **2** |
| **Total** | **38** |

The seven workflows promoted during the four-role implementation are the clean
appointment paths and related role views shown as Verified above. The manager
confirmed-appointments display remains Migrated because it lacks a dedicated service-level verification;
the email/SMS reminder path and legacy notification pipeline remain Legacy Only.

## Rule-source reconciliation

The canonical eight alert predicates are extracted from `src/Authentication/Vitals.java`
and tested in `demo/poc/domain/VitalsAlertService` (11 tests). The legacy
`EmergencyAlertSystem.NotificationService` is a different concern: it emits a
notification and contains the discovered blood-sugar threshold disagreement. Keeping
that trigger path Legacy Only avoids silently changing `src/` or claiming that the
external notification pipeline was migrated.

## Known legacy findings (read-only)

- `NotificationService.sendAlert()` uses a blood-sugar upper threshold of 120 mg/dL, while `Vitals.java` uses 200 mg/dL.
- `Patient.showDashboard()` and `Doctor.showDashboard()` contain switch fall-through paths because cases lack `break` statements.

These findings are documented for future migration work and were not changed in the
legacy source tree.
