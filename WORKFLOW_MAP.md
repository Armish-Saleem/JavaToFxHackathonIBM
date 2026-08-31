# WORKFLOW_MAP.md — RPMS Console Workflow Map

Every user-facing console workflow, with full traceability to source files, database tables, business rules, and the required JavaFX target.

---

## WF-01: Application Start / Main Menu

| Field | Detail |
|-------|--------|
| Console entry point | `JavaApplication24.main()` → `MainMenu.showMainMenu()` |
| Participating files | `src/JavaApplication24.java`, `src/Authentication/MainMenu.java` |
| Key methods | `MainMenu.showMainMenu()` |
| Data/DB dependencies | none |
| Business rules | Loop until choice == 3; valid choices 1–3 |
| Required FX screen | `MainLayout.fxml` `mainMenu` VBox (already exists in legacy FX) |
| Expected behaviour | Display "Welcome to Hospital Management System"; offer Sign Up, Log In, Exit |

---

## WF-02: Sign Up

| Field | Detail |
|-------|--------|
| Console entry point | `MainMenu` → choice 1 → `Authentication.getInstance().signUp()` |
| Participating files | `src/Authentication/Authentication.java`, `src/Authentication/DatabaseManager.java` |
| Key methods | `Authentication.signUp()`, `DatabaseManager.insertUser/insertDoctor/insertPatient()` |
| Data/DB dependencies | Tables: `user`, `doctor`, `patient` |
| Business rules | Email must contain `@`; password ≥ 6 chars with upper/lower/symbol; phone `+92` + 10 digits; age 1–110; gender male/female; administrator email locked to `admin_RPMSproject@gmail.com`; appointment manager email locked to `apptManager_RPMSproject@gmail.com` |
| Required FX screen | `signUpForm` VBox with `roleChoiceBox`, dynamic `doctorFields`/`patientFields` (already exists in `MainLayout.fxml`; also handled in `MainController.handleSignUp()`) |
| Expected behaviour | Register user in DB; confirm role-specific insertion; show success or error |

---

## WF-03: Log In

| Field | Detail |
|-------|--------|
| Console entry point | `MainMenu` → choice 2 → `Authentication.getInstance().logIn()` |
| Participating files | `src/Authentication/Authentication.java`, `src/Authentication/DatabaseManager.java` |
| Key methods | `Authentication.logIn()`, `DatabaseManager.getUserByEmailAndPassword()` |
| Data/DB dependencies | Tables: `user`, `doctor`, `patient` |
| Business rules | Match by email + password; route to role dashboard |
| Required FX screen | `loginForm` VBox (already exists); `Authentication.logInWithGui()` for FX path |
| Expected behaviour | Authenticate; display role dashboard |

---

## WF-04: Patient — Upload Vitals

| Field | Detail |
|-------|--------|
| Console entry point | `Patient.showDashboard()` → choice 1 → `Patient.uploadVitals()` |
| Participating files | `src/Authentication/Patient.java`, `src/Authentication/Vitals.java`, `src/Authentication/EmergencyAlertSystem.java`, `src/Authentication/DatabaseManager.java` |
| Key methods | `Patient.uploadVitals()`, `Vitals.setVitals(Patient)`, `DatabaseManager.insertVitals()`, `NotificationService.sendAlert(Patient)`, `DatabaseManager.getPatientVitals()` |
| Data/DB dependencies | Tables: `vitals`, `vitals_allergies`, `patient_doctor` (to find doctors for alert) |
| Business rules | All 8 vitals abnormality rules evaluated after upload; if any abnormal, `NotificationService.sendAlert()` fires; alert appended to assigned doctors' in-memory `alerts` list |
| Required FX screen | Patient dashboard "Upload Vitals" button; vitals form with all 11 fields; alert summary display |
| Expected behaviour | Collect 11 vitals fields; persist to DB; evaluate 8 thresholds; notify assigned doctors of any abnormal values |

> **Key alert rules (must be preserved):**
> - Temperature: < 95 or > 103 °F
> - Systolic BP: < 90 or > 180 mmHg; Diastolic BP: < 60 or > 120 mmHg
> - Heart Rate: < 50 or > 120 bpm
> - Respiratory Rate: < 10 or > 24 breaths/min
> - Oxygen Saturation: < 92 %
> - Blood Sugar: < 60 or > 200 mg/dL
> - BMI: < 16 or > 40 (height ft × 0.3048)
> - Allergies: count > 3 OR list contains "anaphylaxis" or "drug"

---

## WF-05: Patient — View Vitals

| Field | Detail |
|-------|--------|
| Console entry point | `Patient.showDashboard()` → choice 4 → `Patient.showAllVitals()` |
| Participating files | `src/Authentication/Patient.java`, `src/Authentication/DatabaseManager.java` |
| Key methods | `Patient.showAllVitals()`, `DatabaseManager.getPatientVitals()` |
| Data/DB dependencies | Tables: `vitals`, `vitals_allergies` (ORDER BY recordedAt DESC) |
| Business rules | If no vitals, show "You have no vitals uploaded yet" |
| Required FX screen | Patient dashboard vitals list; `(!)` flags on abnormal values |
| Expected behaviour | List all vitals records, newest first; mark abnormal fields |

---

## WF-06: Patient — Request Appointment

| Field | Detail |
|-------|--------|
| Console entry point | `Patient.showDashboard()` → choice 12 → `Patient.requestAppointment()` |
| Participating files | `src/Authentication/Patient.java`, `src/Authentication/AppointmentRequest.java`, `src/Authentication/DatabaseManager.java` |
| Key methods | `Patient.requestAppointment()`, `AppointmentRequest.setAppointmentRequest(Patient)`, `DatabaseManager.insertAppointmentRequest()`, `DatabaseManager.getPatientVitals()` |
| Data/DB dependencies | Tables: `appointment_request`, `vitals` |
| Business rules | **Patient must have at least one vitals record**; request created with UUID, status "Pending"; latest vitals attached to request |
| Required FX screen | Patient dashboard "Request Appointment" button; confirmation message |
| Expected behaviour | Validate vitals exist; create pending request; persist to DB |

---

## WF-07: Patient — View Appointments

| Field | Detail |
|-------|--------|
| Console entry point | `Patient.showDashboard()` → choice 2 → `Patient.showmyAppointments()` |
| Participating files | `src/Authentication/Patient.java`, `src/Authentication/DatabaseManager.java` |
| Key methods | `Patient.showmyAppointments()`, `DatabaseManager.getPatientAppointments()` |
| Data/DB dependencies | Tables: `appointment` (filter by patientId) |
| Business rules | Show all appointments with date, time, doctor name |
| Required FX screen | Patient appointments list view |
| Expected behaviour | List confirmed appointments |

---

## WF-08: Patient — View Assigned Doctors

| Field | Detail |
|-------|--------|
| Console entry point | `Patient.showDashboard()` → choice 3 → `Patient.showAllMyDoctors()` |
| Participating files | `src/Authentication/Patient.java`, `src/Authentication/DatabaseManager.java` |
| Key methods | `Patient.showAllMyDoctors()`, `DatabaseManager.getAssignedDoctorsForPatient()`, `DatabaseManager.getAssignedPatientsForDoctor()`, `DatabaseManager.getDoctorAppointments()` |
| Data/DB dependencies | Tables: `patient_doctor`, `doctor`, `user`, `appointment` |
| Business rules | None specific |
| Required FX screen | Patient doctors list with speciality and patient/appointment counts |
| Expected behaviour | List each assigned doctor with name, speciality, patient count, appointment count |

---

## WF-09: Patient — View Feedbacks

| Field | Detail |
|-------|--------|
| Console entry point | `Patient.showDashboard()` → choice 5 → `Patient.showmyfeedbacks()` |
| Participating files | `src/Authentication/Patient.java`, `src/Authentication/DatabaseManager.java` |
| Key methods | `Patient.showmyfeedbacks()`, `DatabaseManager.getPatientFeedbacks()` |
| Data/DB dependencies | Tables: `feedback` (filter by PatientId) |
| Business rules | If none, show "You have no feedbacks" |
| Required FX screen | Patient feedbacks list view |
| Expected behaviour | List all feedback entries from doctors |

---

## WF-10: Patient — View Prescriptions

| Field | Detail |
|-------|--------|
| Console entry point | `Patient.showDashboard()` → choice 6 → `Patient.showmyprescriptions()` |
| Participating files | `src/Authentication/Patient.java`, `src/Authentication/DatabaseManager.java` |
| Key methods | `Patient.showmyprescriptions()`, `DatabaseManager.getPatientPrescriptions()` |
| Data/DB dependencies | Tables: `prescription`, `prescription_medications` |
| Business rules | If none, show "You have no prescriptions" |
| Required FX screen | Patient prescriptions list with medication lists |
| Expected behaviour | List all prescriptions with medications |

---

## WF-11: Patient — View Medical History (Reports)

| Field | Detail |
|-------|--------|
| Console entry point | `Patient.showDashboard()` → choice 7 → `Patient.showMedicalHistory()` |
| Participating files | `src/Authentication/Patient.java`, `src/Authentication/DatabaseManager.java` |
| Key methods | `Patient.showMedicalHistory()`, `DatabaseManager.getPatientReports()` |
| Data/DB dependencies | Tables: `report` (filter by patientID) |
| Business rules | If none, show "You have no Medical History yet" |
| Required FX screen | Patient medical history list view |
| Expected behaviour | List all report records |

---

## WF-12: Patient — View Notifications (Messages)

| Field | Detail |
|-------|--------|
| Console entry point | `Patient.showDashboard()` → choice 8 → `Patient.showNotifications()` |
| Participating files | `src/Authentication/Patient.java`, `src/Authentication/DatabaseManager.java` |
| Key methods | `Patient.showNotifications()`, `DatabaseManager.getMessagesForUser()` |
| Data/DB dependencies | Tables: `messages` (filter by receiverId) |
| Business rules | Messages ordered by sentDate DESC, sentTime DESC |
| Required FX screen | Patient notifications list view |
| Expected behaviour | List all received messages from doctors |

---

## WF-13: Patient — Press Panic Button

| Field | Detail |
|-------|--------|
| Console entry point | `Patient.showDashboard()` → choice 9 → `Patient.pressPanicButton()` |
| Participating files | `src/Authentication/Patient.java`, `src/Authentication/EmergencyAlertSystem.java`, `src/Authentication/DatabaseManager.java` |
| Key methods | `Patient.pressPanicButton()`, `PanicButton.sendAlert(Patient)`, `DatabaseManager.insertPanicAlert()`, `DatabaseManager.getAssignedDoctorsForPatient()` |
| Data/DB dependencies | Tables: `panic_alerts`, `patient_doctor` |
| Business rules | Creates "Panic Situation" alert; persists to `panic_alerts` for every assigned doctor |
| Required FX screen | Panic button; confirmation message |
| Expected behaviour | Store panic alert for all assigned doctors |

---

## WF-14: Patient — Request Video Call

| Field | Detail |
|-------|--------|
| Console entry point | `Patient.showDashboard()` → choice 10 → `Patient.VideoCall()` |
| Participating files | `src/Authentication/Patient.java`, `src/Authentication/ChatServer.java` |
| Key methods | `Patient.VideoCall()`, `VideoChat.call(Patient)` |
| Data/DB dependencies | Tables: `patient_doctor` |
| Business rules | Must have assigned doctors; match by phone number; video call is a stub (no real implementation) |
| Required FX screen | Video call stub dialog |
| Expected behaviour | Print "Requesting video call!" — stub; no real video connection |

---

## WF-15: Patient — Chat with Doctor

| Field | Detail |
|-------|--------|
| Console entry point | `Patient.showDashboard()` → choice 11 → `Patient.TextChat()` |
| Participating files | `src/Authentication/Patient.java`, `src/Authentication/ChatServer.java`, `src/Authentication/DatabaseManager.java` |
| Key methods | `Patient.TextChat()`, `ChatwithDoc.chat(Patient)`, `DatabaseManager.insertMessage()`, `DatabaseManager.getAssignedDoctorsForPatient()` |
| Data/DB dependencies | Tables: `messages`, `patient_doctor` |
| Business rules | Must have assigned doctors; select doctor by phone number; message persisted with senderId, receiverId, timestamp |
| Required FX screen | Patient chat with doctor dialog/panel |
| Expected behaviour | Select doctor by phone; enter message; persist to messages table |

---

## WF-16: Patient — Update Age

| Field | Detail |
|-------|--------|
| Console entry point | `Patient.showDashboard()` → choice 13 → `Patient.UpdateAge()` |
| Participating files | `src/Authentication/Patient.java`, `src/Authentication/DatabaseManager.java` |
| Key methods | `Patient.UpdateAge()`, `DatabaseManager.updatePatientAge()` |
| Data/DB dependencies | Tables: `patient` |
| Business rules | No age validation in this method (validation is only in sign-up) |
| Required FX screen | Patient profile age update field |
| Expected behaviour | Update age in patient table |

---

## WF-17: Doctor — View Assigned Patients

| Field | Detail |
|-------|--------|
| Console entry point | `Doctor.showDashboard()` → choice 1 → `Doctor.showAllMyPatients()` |
| Participating files | `src/Authentication/Doctor.java`, `src/Authentication/DatabaseManager.java` |
| Key methods | `Doctor.showAllMyPatients()`, `DatabaseManager.getAssignedPatientsForDoctor()`, `DatabaseManager.getDoctorAppointments()` |
| Data/DB dependencies | Tables: `patient_doctor`, `patient`, `user`, `appointment` |
| Business rules | Loads assigned patients and own appointments into memory |
| Required FX screen | Doctor patients list view |
| Expected behaviour | List all assigned patients |

---

## WF-18: Doctor — View Appointments

| Field | Detail |
|-------|--------|
| Console entry point | `Doctor.showDashboard()` → choice 2 → `Doctor.showmyAppointments()` |
| Participating files | `src/Authentication/Doctor.java`, `src/Authentication/DatabaseManager.java` |
| Key methods | `Doctor.showmyAppointments()`, `DatabaseManager.getDoctorAppointments()` |
| Data/DB dependencies | Tables: `appointment` (filter by assignedDoctorId) |
| Business rules | If none, show message |
| Required FX screen | Doctor appointments list view |
| Expected behaviour | List appointments with date, time, patient name |

---

## WF-19: Doctor — Provide Feedback

| Field | Detail |
|-------|--------|
| Console entry point | `Doctor.showDashboard()` → choice 3 → `Doctor.provideFeedback()` |
| Participating files | `src/Authentication/Doctor.java`, `src/Authentication/Feedback.java`, `src/Authentication/DatabaseManager.java` |
| Key methods | `Doctor.provideFeedback()`, `Feedback.setFeedback(Doctor, Patient)`, `DatabaseManager.insertFeedback()` |
| Data/DB dependencies | Tables: `feedback`, `patient_doctor` |
| Business rules | Can only give feedback to assigned patients; dateIssued = today |
| Required FX screen | Doctor feedback dialog; patient selection; note input |
| Expected behaviour | Select patient; enter note; persist feedback |

---

## WF-20: Doctor — Write Prescription

| Field | Detail |
|-------|--------|
| Console entry point | `Doctor.showDashboard()` → choice 4 → `Doctor.writePrescription()` |
| Participating files | `src/Authentication/Doctor.java`, `src/Authentication/Prescription.java`, `src/Authentication/DatabaseManager.java` |
| Key methods | `Doctor.writePrescription()`, `Prescription.setPrescription(Doctor, Patient)`, `DatabaseManager.insertPrescription()` |
| Data/DB dependencies | Tables: `prescription`, `prescription_medications`, `patient_doctor` |
| Business rules | Can only prescribe to assigned patients; dateIssued = today; UUID retry on duplicate |
| Required FX screen | Doctor prescription dialog; patient selection; medication count + list |
| Expected behaviour | Select patient; enter medications; persist prescription |

---

## WF-21: Doctor — Generate Report

| Field | Detail |
|-------|--------|
| Console entry point | `Doctor.showDashboard()` → choice 5 → `Doctor.MakeReport()` |
| Participating files | `src/Authentication/Doctor.java`, `src/Authentication/Report.java`, `src/Authentication/DatabaseManager.java` |
| Key methods | `Doctor.MakeReport()`, `Report.generateReport(Doctor, Patient)`, `DatabaseManager.getPatientVitals()`, `DatabaseManager.insertReport()` |
| Data/DB dependencies | Tables: `report`, `vitals`, `patient_doctor` |
| Business rules | Can only report on assigned patients; shows latest vitals before accepting diagnosis; followUpDate = today + 15 days |
| Required FX screen | Doctor report generation dialog; patient selection; latest vitals display; diagnosis input |
| Expected behaviour | Show latest vitals; collect diagnosis; persist report |

---

## WF-22: Doctor — View Notifications (Messages)

| Field | Detail |
|-------|--------|
| Console entry point | `Doctor.showDashboard()` → choice 6 → `Doctor.showNotifications()` |
| Participating files | `src/Authentication/Doctor.java`, `src/Authentication/DatabaseManager.java` |
| Key methods | `Doctor.showNotifications()`, `DatabaseManager.getMessagesForUser()` |
| Data/DB dependencies | Tables: `messages` |
| Business rules | Same as patient notifications |
| Required FX screen | Doctor notifications list |
| Expected behaviour | List all received messages from patients |

---

## WF-23: Doctor — Text Patient

| Field | Detail |
|-------|--------|
| Console entry point | `Doctor.showDashboard()` → choice 7 → `Doctor.TextChat()` |
| Participating files | `src/Authentication/Doctor.java`, `src/Authentication/ChatServer.java`, `src/Authentication/DatabaseManager.java` |
| Key methods | `Doctor.TextChat()`, `ChatwithPat.chat(Doctor)`, `DatabaseManager.insertMessage()` |
| Data/DB dependencies | Tables: `messages`, `patient_doctor` |
| Business rules | Match patient by phone number; can only message assigned patients |
| Required FX screen | Doctor chat dialog; patient selection; message input |
| Expected behaviour | Select patient by phone; enter message; persist to messages table |

---

## WF-24: Doctor — View Patient Medical History

| Field | Detail |
|-------|--------|
| Console entry point | `Doctor.showDashboard()` → choice 8 → `Doctor.showPatDetails()` |
| Participating files | `src/Authentication/Doctor.java`, `src/Authentication/DatabaseManager.java` |
| Key methods | `Doctor.showPatDetails()`, `DatabaseManager.getPatientVitals()`, `DatabaseManager.getPatientReports()`, `DatabaseManager.getPatientPrescriptions()`, `DatabaseManager.getPatientFeedbacks()` |
| Data/DB dependencies | Tables: `vitals`, `vitals_allergies`, `report`, `prescription`, `prescription_medications`, `feedback`, `patient_doctor` |
| Business rules | Only for assigned patients |
| Required FX screen | Doctor patient history panel; tabbed or scrollable vitals, reports, prescriptions, feedbacks |
| Expected behaviour | Show full history: vitals, reports, prescriptions, feedbacks |

---

## WF-25: Doctor — View Panic Alerts

| Field | Detail |
|-------|--------|
| Console entry point | `Doctor.showDashboard()` → choice 9 → `Doctor.showPanics()` |
| Participating files | `src/Authentication/Doctor.java`, `src/Authentication/DatabaseManager.java` |
| Key methods | `Doctor.showPanics()`, `DatabaseManager.getPanicAlertsForDoctor()` |
| Data/DB dependencies | Tables: `panic_alerts` |
| Business rules | None |
| Required FX screen | Doctor panic alerts list |
| Expected behaviour | List all panic alert messages for this doctor |

---

## WF-26: Doctor — View Alarming Vitals

| Field | Detail |
|-------|--------|
| Console entry point | `Doctor.showDashboard()` → choice 10 → `Doctor.showAlarmingVitals()` |
| Participating files | `src/Authentication/Doctor.java`, `src/Authentication/DatabaseManager.java` |
| Key methods | `Doctor.showAlarmingVitals()`, `DatabaseManager.getAlarmingVitals()` |
| Data/DB dependencies | Tables: `vitals`, `vitals_allergies` |
| Business rules | DB query applies all 8 threshold checks; returns any vitals row violating any rule |
| Required FX screen | Doctor alarming vitals list with `(!)` highlighting |
| Expected behaviour | List all vitals records across all patients that breach any threshold |

---

## WF-27: Appointment Manager — View Appointment Requests

| Field | Detail |
|-------|--------|
| Console entry point | `AppointmentManager.showDashboard()` → choice 1 → `viewApptReq()` |
| Participating files | `src/Authentication/AppointmentManager.java`, `src/Authentication/DatabaseManager.java` |
| Key methods | `AppointmentManager.viewApptReq()`, `DatabaseManager.getPendingAppointmentRequests()` |
| Data/DB dependencies | Tables: `appointment_request` (status = 'Pending'), `user`, `vitals` |
| Business rules | Fetches pending requests only; includes patient name and latest vitals |
| Required FX screen | Appointment manager requests list |
| Expected behaviour | List all pending appointment requests |

---

## WF-28: Appointment Manager — Confirm Appointment

| Field | Detail |
|-------|--------|
| Console entry point | `AppointmentManager.showDashboard()` → choice 3 → `confirmAppt()` |
| Participating files | `src/Authentication/AppointmentManager.java`, `src/Authentication/Appointment.java`, `src/Authentication/ReminderService.java`, `src/Authentication/DatabaseManager.java` |
| Key methods | `AppointmentManager.confirmAppt()`, `Appointment.setAppointment(AppointmentRequest)`, `DatabaseManager.insertAppointment()`, `DatabaseManager.updateAppointmentRequestStatus()`, `EmailReminders.sendNotification()`, `SMSReminders.sendNotification()` |
| Data/DB dependencies | Tables: `appointment_request`, `appointment`, `patient_doctor` |
| Business rules | Select pending request by ID; assign doctor (from static User.doctors list); set date/time; insert appointment; update request to 'Confirmed'; send email + SMS to patient and doctor |
| Required FX screen | Appointment manager confirmation dialog; request selection; doctor, date, time inputs |
| Expected behaviour | Confirm selected request; create appointment; send email + SMS reminders (stub in demo) |

---

## WF-29: Appointment Manager — Cancel Appointment

| Field | Detail |
|-------|--------|
| Console entry point | `AppointmentManager.showDashboard()` → choice 4 → `cancelAppointment()` |
| Participating files | `src/Authentication/AppointmentManager.java`, `src/Authentication/DatabaseManager.java` |
| Key methods | `AppointmentManager.cancelAppointment()`, `DatabaseManager.deleteAppointment()` |
| Data/DB dependencies | Tables: `appointment` |
| Business rules | Deletes appointment by apptId |
| Required FX screen | Appointment manager cancel dialog; appointment selection |
| Expected behaviour | Delete appointment from DB |

---

## WF-30: Appointment Manager — View Confirmed Appointments

| Field | Detail |
|-------|--------|
| Console entry point | `AppointmentManager.showDashboard()` → choice 2 → `viewAppointments()` |
| Participating files | `src/Authentication/AppointmentManager.java`, `src/Authentication/DatabaseManager.java` |
| Key methods | `AppointmentManager.viewAppointments()`, `DatabaseManager.getConfirmedAppointments()` |
| Data/DB dependencies | Tables: `appointment` (status = 'Confirmed') |
| Business rules | None |
| Required FX screen | Confirmed appointments list |
| Expected behaviour | List all confirmed appointments |

---

## WF-31: Appointment Manager — Show All Patients / Doctors

| Field | Detail |
|-------|--------|
| Console entry point | `AppointmentManager.showDashboard()` → choice 5/6 |
| Participating files | `src/Authentication/AppointmentManager.java`, `src/Authentication/DatabaseManager.java` |
| Key methods | `AppointmentManager.showPatients()`, `AppointmentManager.showDoctors()` |
| Data/DB dependencies | Tables: `user`, `patient`, `doctor` |
| Business rules | None |
| Required FX screen | Appointment manager patients/doctors list views |
| Expected behaviour | List all patients or all doctors |

---

## WF-32: Administrator — Remove Patient

| Field | Detail |
|-------|--------|
| Console entry point | `Administrator.showDashboard()` → choice 1 → `removePatients()` |
| Participating files | `src/Authentication/Administrator.java`, `src/Authentication/DatabaseManager.java` |
| Key methods | `Administrator.removePatients()`, `DatabaseManager.getAllPatients()`, `DatabaseManager.deleteUser()` |
| Data/DB dependencies | Tables: `user`, `patient`, `patient_doctor`, `appointment`, `feedback` |
| Business rules | Cascade delete: removes from patient_doctor, appointment, feedback before user |
| Required FX screen | Admin remove patient dialog; patient selection |
| Expected behaviour | Delete patient and all associated data |

---

## WF-33: Administrator — Remove Doctor

| Field | Detail |
|-------|--------|
| Console entry point | `Administrator.showDashboard()` → choice 2 → `removeDoctors()` |
| Participating files | `src/Authentication/Administrator.java`, `src/Authentication/DatabaseManager.java` |
| Key methods | `Administrator.removeDoctors()`, `DatabaseManager.deleteUser()` |
| Data/DB dependencies | Tables: `user`, `doctor`, `patient_doctor`, `appointment`, `feedback` |
| Business rules | Same cascade delete as removePatients |
| Required FX screen | Admin remove doctor dialog |
| Expected behaviour | Delete doctor and cascade |

---

## WF-34: Administrator — Show All Patients / Doctors / Appointments

| Field | Detail |
|-------|--------|
| Console entry point | `Administrator.showDashboard()` → choices 3/4/5 |
| Participating files | `src/Authentication/Administrator.java`, `src/Authentication/DatabaseManager.java` |
| Key methods | `Administrator.showPatients()`, `Administrator.showDoctors()`, `Administrator.showallAppt()` |
| Data/DB dependencies | Tables: `user`, `patient`, `doctor`, `appointment` |
| Business rules | showallAppt() shows status = 'Confirmed' only |
| Required FX screen | Admin overview lists |
| Expected behaviour | Display all records |

---

## WF-35: Reminder Notification (triggered by WF-28)

| Field | Detail |
|-------|--------|
| Console entry point | Called inside `AppointmentManager.confirmAppt()` |
| Participating files | `src/Authentication/ReminderService.java` |
| Key methods | `EmailReminders.sendNotification(Appointment)`, `SMSReminders.sendNotification(Appointment)` |
| Data/DB dependencies | none (uses Appointment object fields) |
| Business rules | Both patient AND doctor receive email; both receive SMS |
| Required FX screen | No separate screen; stub implementation required for demo |
| Expected behaviour | **MUST be stubbed** in all demo/migration work; production sends via Gmail + Twilio |

---

## WF-36: Vitals Alert / Notification Service (triggered by WF-04)

| Field | Detail |
|-------|--------|
| Console entry point | Called inside `Patient.uploadVitals()` |
| Participating files | `src/Authentication/EmergencyAlertSystem.java`, `src/Authentication/DatabaseManager.java` |
| Key methods | `NotificationService.sendAlert(Patient)`, `DatabaseManager.getPatientVitals()` |
| Data/DB dependencies | Tables: `vitals`, `vitals_allergies` |
| Business rules | Applies 8 threshold checks (with blood sugar inconsistency: upper limit is 120, not 200 as in Vitals.java — **known bug**); adds alert to assigned doctors' in-memory list |
| Required FX screen | Alert notification in doctor dashboard |
| Expected behaviour | Evaluate vitals; store alert messages in doctor's in-memory alerts list |

---

## WF-37: Logout

| Field | Detail |
|-------|--------|
| Console entry point | Any dashboard → last choice → `User.logOut()` |
| Participating files | `src/Authentication/User.java`, `src/Authentication/MainMenu.java` |
| Key methods | `User.logOut()`, `MainMenu.showMainMenu()` |
| Data/DB dependencies | none |
| Business rules | Prints "Logging out"; returns to main menu |
| Required FX screen | Hide current dashboard, show main menu (already in `MainController.handleLogout()`) |
| Expected behaviour | Clear session; return to main menu |

---

## WF-38: Demo Vertical Slice (POC only)

| Field | Detail |
|-------|--------|
| Console entry point | `demo/src/main/java/poc/DemoConsoleApp.java` |
| Participating files | `demo/poc/domain/VitalsAlertService.java`, `demo/poc/domain/VitalsRecord.java`, `demo/poc/domain/PatientRecord.java`, `demo/poc/domain/AlertResult.java`, `demo/poc/data/SyntheticPatientRepository.java`, `demo/poc/app/PatientMonitoringService.java`, `demo/poc/ui/DemoController.java`, `demo/src/main/resources/poc/ui/DemoView.fxml` |
| Key methods | `PatientMonitoringService.getPatients()`, `PatientMonitoringService.getPatientDetail()`, `VitalsAlertService.evaluate()`, `DemoController.showPatientDetail()` |
| Data/DB dependencies | none (synthetic in-memory data only) |
| Business rules | All 8 vitals alert rules via VitalsAlertService; 4 synthetic patients |
| Required FX screen | `DemoView.fxml` with patient ListView + vitals panel + alert banner |
| Expected behaviour | Display fictional patients; select one; show latest vitals; show alert banner |
