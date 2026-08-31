# CONSOLE_TO_FX_PLAYBOOK.md — Bob Migration Cycle

Reusable step-by-step cycle for migrating one RPMS console workflow to a clean JavaFX screen.
Each step includes file references, commands, and verification criteria.

---

## The 12-Step Migration Cycle

```
1. Understand metadata
2. Select workflow
3. Identify dependencies
4. Extract shared service (if not already extracted)
5. Build JavaFX adapter/controller
6. Preserve console adapter (do not delete legacy)
7. Add parity tests
8. Compile
9. Run
10. Verify
11. Update coverage
12. Commit
```

---

### Step 1 — Understand Metadata

**Before touching any code**, read:
- [`migration/PROJECT_CONTEXT.md`](../migration/PROJECT_CONTEXT.md) — architecture, constraints, business rules
- [`migration/WORKFLOW_MAP.md`](../migration/WORKFLOW_MAP.md) — locate the target workflow (WF-XX)
- [`migration/MIGRATION_COVERAGE.md`](../migration/MIGRATION_COVERAGE.md) — confirm current status
- [`migration/project-metadata.json`](../migration/project-metadata.json) — look up all files involved in the workflow

**Verify path exists** for every file listed in the workflow's `participating_files`.

---

### Step 2 — Select Workflow

Pick one workflow from `WORKFLOW_MAP.md` whose status is **Legacy Only** or **Partially Migrated**.

Record:
- Target workflow ID (e.g., `WF-04`)
- Participating legacy files
- Database tables accessed
- Business rules that must be preserved
- Which legacy methods contain console I/O (those need the service-extraction step)

---

### Step 3 — Identify Dependencies

For the target workflow, map:

| Concern | Legacy location | Clean target |
|---------|----------------|-------------|
| Business rules | `Vitals.java` lines 66-79, or other domain class | Extract to `poc.domain.*` service class |
| Data access | `DatabaseManager.*` methods | Create a repository interface like `poc.data.PatientRepository` |
| Console I/O | `Scanner` + `System.out` in domain methods | Eliminate; data flows through method parameters/return values |
| External services | `ReminderService`, email, SMS | Stub with no-op implementation |

Check whether the required service already exists in `demo/src/main/java/poc/`:
- **VitalsAlertService** — all 8 alert rules ✅
- **PatientMonitoringService** — service facade pattern ✅
- **SyntheticPatientRepository** — in-memory data pattern ✅

If not, create it under `demo/src/main/java/poc/`.

---

### Step 4 — Extract Shared Service

**Only if** the business logic is not yet clean (i.e., it contains Scanner reads or System.out, or calls DatabaseManager directly):

1. Create a new class under `demo/src/main/java/poc/domain/` (e.g., `AppointmentService.java`)
2. Copy the **pure logic only** — no Scanner, no System.out, no DatabaseManager
3. Input comes from method parameters; output is a return value or domain object
4. Reference example: [`demo/src/main/java/poc/domain/VitalsAlertService.java`](../demo/src/main/java/poc/domain/VitalsAlertService.java)
5. **Do not modify any file under `src/`**

For data access, create a repository interface (e.g., `AppointmentRepository`) under `demo/src/main/java/poc/data/` following the pattern in [`demo/src/main/java/poc/data/PatientRepository.java`](../demo/src/main/java/poc/data/PatientRepository.java).

Traceability requirement: add a Javadoc comment to every service method naming the exact legacy source file and line number it replaces (see `VitalsAlertService.java` for the pattern).

---

### Step 5 — Build JavaFX Controller

1. Create a new FXML file under `demo/src/main/resources/poc/ui/` (e.g., `VitalsUploadView.fxml`)
2. Create a matching controller under `demo/src/main/java/poc/ui/` (e.g., `VitalsUploadController.java`)
3. Wire the controller to the shared service (not to DatabaseManager or Authentication directly)
4. Reference example: [`demo/src/main/java/poc/ui/DemoController.java`](../demo/src/main/java/poc/ui/DemoController.java)

**Controller rules** (from HACKATHON_START_HERE.md):
- No SQL or `DatabaseManager` imports in the controller
- No `Authentication.*` imports in the controller
- No `System.setIn()`/`System.setOut()` redirection
- No `Scanner` in the controller
- All business logic delegated to the service layer
- UI thread updates only via `Platform.runLater()` for background operations

---

### Step 6 — Preserve Console Adapter

Do **not** delete or modify any file under `src/`. The console application must remain runnable.

If the new JavaFX screen needs a database repository, create a `poc.data.DatabasePatientRepository` (or similar) that implements the repository interface using `DatabaseManager` calls — but keep `DatabaseManager` itself untouched.

This keeps the console path and the JavaFX path as two separate adapters of the same service.

---

### Step 7 — Add Parity Tests

For every business rule in the migrated workflow, add a JUnit 5 test to `demo/src/test/java/poc/domain/`.

Test naming convention: `<condition>_<expectedResult>` (e.g., `vitalsWithHighTemp_triggersAlert`).

Minimum test coverage:
- Normal input → no alert / expected result
- Each boundary condition where a rule fires
- Multi-rule scenario (if applicable)

Reference: [`demo/src/test/java/poc/domain/VitalsAlertServiceTest.java`](../demo/src/test/java/poc/domain/VitalsAlertServiceTest.java) — 11 tests, 8 rules, 0 DB or I/O.

---

### Step 8 — Compile

From the `demo/` directory:
```powershell
cd demo
mvn compile
```

Expected: `BUILD SUCCESS` with 0 errors and 0 warnings.

If there are JavaFX module errors, check that `demo/pom.xml` contains the `javafx-controls` and `javafx-fxml` dependencies (already present at version 24.0.1).

---

### Step 9 — Run

Run tests:
```powershell
cd demo
mvn test
```

Run the JavaFX demo application:
```powershell
cd demo
mvn javafx:run
```

Run the console demo:
```powershell
cd demo
mvn exec:java -Dexec.mainClass=poc.DemoConsoleApp
```

---

### Step 10 — Verify

Check:
1. All JUnit 5 tests pass (`BUILD SUCCESS`, 0 failures)
2. Every business rule from `WORKFLOW_MAP.md` for the target workflow is covered by a test
3. The JavaFX screen displays correctly without errors in the console
4. The controller contains no direct DB calls and no `System.setIn()`/`System.setOut()` usage
5. No credentials or personal data appear in any new file
6. The legacy console application still compiles (do not break `src/`)

---

### Step 11 — Update Coverage

Edit [`migration/MIGRATION_COVERAGE.md`](../migration/MIGRATION_COVERAGE.md):
1. Change the workflow's status from **Legacy Only** or **Partially Migrated** to **Migrated** or **Verified**
2. Note which new files were created
3. Update the summary counts

---

### Step 12 — Commit

Commit only `demo/` and `migration/` changes. Never commit changes to `src/`.

---

## File-and-Method Traceability Reference

For the most common migration targets:

### Vitals Alert Logic
| Legacy | Clean |
|--------|-------|
| `src/Authentication/Vitals.java` lines 66-79 (8 `isXxxAbnormal()` methods) | `demo/poc/domain/VitalsAlertService.java` `evaluate()` + 8 private check methods |
| `src/Authentication/EmergencyAlertSystem.java` `NotificationService.sendAlert()` | Covered by `VitalsAlertService` (note blood sugar inconsistency: legacy uses > 120, Vitals.java uses > 200) |

### Patient Data Access
| Legacy | Pattern to follow |
|--------|-----------------|
| `DatabaseManager.getAllPatients()` | `PatientRepository.getAllPatients()` |
| `DatabaseManager.getPatientVitals(patientId)` | `PatientRepository.getLatestVitals(patientId)` |
| `DatabaseManager.getAssignedDoctorsForPatient(patientId)` | New `DoctorRepository` interface |

### Service Facade
| Legacy | Clean |
|--------|-------|
| `Patient.showDashboard()` calling `dbManager.*` directly | `PatientMonitoringService.getPatientDetail()` coordinating repo + alert |
| `MainController.handleXxx()` calling `dbManager.*` directly | New service class injected into controller |

### Controller Pattern
| Anti-pattern (legacy) | Pattern (demo) |
|----------------------|----------------|
| `MainController` creates `new DatabaseManager()` | `DemoController` receives `PatientMonitoringService` via `initialize()` |
| `MainController` calls `System.setIn(inputStream)` | `DemoController` calls `service.getPatientDetail(id)` |
| `MainController` captures `System.out` into `ByteArrayOutputStream` | `DemoController.showPatientDetail()` binds domain objects to FX labels |

---

## Known Bugs to Address During Migration

| Bug | Location | Correct value |
|-----|----------|--------------|
| Blood sugar upper threshold inconsistency | `EmergencyAlertSystem.java` `NotificationService.sendAlert()` uses > 120; `Vitals.java` uses > 200 | Correct value is > 200 mg/dL as in `Vitals.java` line 71 |
| Switch fall-through in Patient dashboard | `Patient.java` `showDashboard()` — no break statements | Each case must break; covered by FX event handler isolation |
| Switch fall-through in Doctor dashboard | `Doctor.java` `showDashboard()` — case 10 falls through to logOut | Same fix |
| Stale static list in appointment confirmation | `Appointment.setAppointment()` searches `User.doctors` static list | Use DB query instead |
| Passwords stored in plain text | `DatabaseManager.getUserByEmailAndPassword()` sends plain text to DB | Out of scope for hackathon; must not be replicated in new code |

---

## Quick Reference: Demo Module Structure

```
demo/src/main/java/poc/
├── DemoConsoleApp.java          ← console entry (reference)
├── app/
│   └── PatientMonitoringService.java   ← service facade (TEMPLATE)
├── data/
│   ├── PatientRepository.java          ← repository interface (TEMPLATE)
│   └── SyntheticPatientRepository.java ← in-memory impl (TEMPLATE)
├── domain/
│   ├── AlertResult.java                ← immutable result value object
│   ├── PatientRecord.java              ← immutable patient record
│   ├── VitalsAlertService.java         ← 8 alert rules (CANONICAL)
│   └── VitalsRecord.java               ← immutable vitals value object
└── ui/
    ├── DemoApp.java                    ← JavaFX entry point
    └── DemoController.java             ← thin controller (TEMPLATE)

demo/src/main/resources/poc/ui/
├── demo.css
└── DemoView.fxml

demo/src/test/java/poc/domain/
└── VitalsAlertServiceTest.java         ← 11 parity tests (TEMPLATE)
```

All new workflows follow this same package layout. New files are placed in the same `demo/` module. The `src/` legacy module is read-only.
