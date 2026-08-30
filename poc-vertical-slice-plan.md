# POC Vertical Slice — Implementation Plan (Revised)

## Environment (verified)

| Item | Value |
|---|---|
| JDK | Oracle JDK 23.0.2 (`C:\Program Files\Java\jdk-23`) |
| Maven | Apache Maven 3.9.9, bundled with NetBeans 24 (`C:\Program Files\NetBeans-24\netbeans\java\maven\bin\mvn.cmd`) |
| JavaFX | 24.0.1 SDK on disk (`C:\Users\armis\Downloads\openjfx-24.0.1_windows-x64_bin-sdk\javafx-sdk-24.0.1`) |
| JavaFX Maven dependency | `org.openjfx : javafx-* : 24.0.1` — compatible with JDK 22+ ✓ |
| Maven run command | `& "C:\Program Files\NetBeans-24\netbeans\java\maven\bin\mvn.cmd" <goal>` (or add NetBeans Maven bin to PATH) |

---

## Overview

Build one self-contained, runnable vertical slice inside a new `demo/` sub-project. The slice demonstrates:

1. A fictional patient list (synthetic, in-memory).
2. Selecting one patient.
3. Viewing that patient's latest vitals.
4. A clear normal / alert status banner showing which of the eight legacy threshold rules fired.

The demo has two interfaces that share the same business logic without duplication:

- **JavaFX UI** (`DemoApp`) — presentation-ready window with a CSS-styled alert banner.
- **Console UI** (`DemoConsoleApp`) — command-line output confirming the same business logic path.

No existing files are modified. MySQL, email, and Twilio are not required.

---

## Architecture — Four Layers

```
demo/src/main/java/poc/
│
├── ui/                         ← UI layer (JavaFX only)
│   ├── DemoApp.java            JavaFX Application entry point
│   ├── DemoController.java     FXML controller, calls PatientMonitoringService
│   └── DemoView.fxml           SplitPane layout, patient list + vitals panel
│
├── app/                        ← Application / service layer
│   └── PatientMonitoringService.java
│                               Orchestrates repository + alert logic;
│                               the only class DemoController and
│                               DemoConsoleApp call
│
├── domain/                     ← Domain / business-logic layer
│   ├── VitalsAlertService.java  Evaluates VitalsRecord → AlertResult
│   │                            Mirrors the 8 legacy rules from Vitals.java
│   ├── PatientRecord.java       Immutable value object
│   ├── VitalsRecord.java        Immutable value object
│   └── AlertResult.java         Immutable value object
│
└── data/                       ← Data / repository layer
    ├── PatientRepository.java   Interface: getAllPatients(), getLatestVitals()
    └── SyntheticPatientRepository.java
                                Hard-coded fictional data; no DB, no I/O

demo/src/main/java/poc/
└── DemoConsoleApp.java         ← Console entry point (top-level, not in ui/)

demo/src/main/resources/poc/ui/
└── DemoView.fxml

demo/src/main/resources/poc/ui/
└── demo.css                    Professional CSS: layout, .banner-ok, .banner-alert

demo/src/test/java/poc/domain/
└── VitalsAlertServiceTest.java JUnit 5, one test per legacy rule + combined case
```

### Layer responsibilities

| Layer | Classes | Responsibility |
|---|---|---|
| **UI** | `DemoApp`, `DemoController`, `DemoView.fxml`, `demo.css` | Layout, event handling, style. Never calls the repository directly. |
| **Application** | `PatientMonitoringService` | Single public façade: `getPatients()`, `getPatientDetail(id)`. Composes repository + `VitalsAlertService`. |
| **Domain** | `VitalsAlertService`, `PatientRecord`, `VitalsRecord`, `AlertResult` | Pure Java; no JavaFX, no I/O, no DB. All eight alert threshold rules live here and only here. |
| **Data** | `PatientRepository` (interface), `SyntheticPatientRepository` | Returns the value objects. Swappable — a future `DatabasePatientRepository` would implement the same interface. |

### Shared logic flow (both interfaces)

```
DemoController / DemoConsoleApp
    ↓ calls
PatientMonitoringService.getPatientDetail(id)
    ↓ calls
SyntheticPatientRepository.getLatestVitals(id)   +   VitalsAlertService.evaluate(vitals, patient)
    ↓ returns
PatientDetail(PatientRecord, VitalsRecord, AlertResult)
```

---

## Traceability to legacy `Vitals.java`

`VitalsAlertService` contains exactly eight private check methods. Each has a Javadoc comment referencing the source line in the original file. The table below is reproduced in that Javadoc.

| # | Check method | Legacy rule (source: `src/Authentication/Vitals.java`) | Threshold |
|---|---|---|---|
| 1 | `checkTemperature` | `isTemperatureAbnormal()` line 66 | `< 95` or `> 103` °F |
| 2 | `checkBloodPressure` | `isBloodPressureAbnormal()` line 67 | systolic `< 90` or `> 180`; diastolic `< 60` or `> 120` mmHg |
| 3 | `checkHeartRate` | `isHeartRateAbnormal()` line 68 | `< 50` or `> 120` bpm |
| 4 | `checkRespiratoryRate` | `isRespiratoryRateAbnormal()` line 69 | `< 10` or `> 24` breaths/min |
| 5 | `checkOxygenSaturation` | `isOxygenSaturationAbnormal()` line 70 | `< 92` % |
| 6 | `checkBloodSugar` | `isBloodSugarAbnormal()` line 71 | `< 60` or `> 200` mg/dL |
| 7 | `checkBMI` | `isBMIAbnormal()` lines 72–76 | BMI `< 16` or `> 40`; height in feet → metres: `h * 0.3048` |
| 8 | `checkAllergies` | `isAllergyAbnormal()` lines 77–79 | `allergyCount > 3` OR list contains `"anaphylaxis"` or `"drug"` |

---

## Files to create

All paths are relative to the workspace root. **No existing files are modified.**

| File | Purpose |
|---|---|
| `demo/pom.xml` | Maven build: JDK 23, JavaFX 24.0.1, JUnit 5, Surefire, javafx-maven-plugin |
| `demo/src/main/java/poc/domain/PatientRecord.java` | Immutable value object: id, name, age, gender |
| `demo/src/main/java/poc/domain/VitalsRecord.java` | Immutable value object: 11 vitals fields matching `Vitals.java` types |
| `demo/src/main/java/poc/domain/AlertResult.java` | Immutable: `hasAlert` boolean + unmodifiable `List<String> alertMessages` |
| `demo/src/main/java/poc/domain/VitalsAlertService.java` | 8 threshold checks, returns `AlertResult`; zero JavaFX/I/O dependencies |
| `demo/src/main/java/poc/data/PatientRepository.java` | Interface: `getAllPatients()`, `getLatestVitals(String id)` |
| `demo/src/main/java/poc/data/SyntheticPatientRepository.java` | 4 fictional patients + 1 VitalsRecord each; no DB |
| `demo/src/main/java/poc/app/PatientMonitoringService.java` | Application service façade; returns `PatientDetail` record |
| `demo/src/main/java/poc/ui/DemoController.java` | FXML controller; calls only `PatientMonitoringService` |
| `demo/src/main/resources/poc/ui/DemoView.fxml` | SplitPane layout |
| `demo/src/main/resources/poc/ui/demo.css` | CSS: layout, `.banner-ok` (green), `.banner-alert` (red/orange) |
| `demo/src/main/java/poc/ui/DemoApp.java` | JavaFX `Application`; loads FXML + CSS, sets stage title |
| `demo/src/main/java/poc/DemoConsoleApp.java` | Console entry point; calls `PatientMonitoringService`, prints results |
| `demo/src/test/java/poc/domain/VitalsAlertServiceTest.java` | JUnit 5: 10 tests, one per legacy rule + combined-alert case |
| `demo/README.md` | Prerequisites, run commands, architecture overview, acceptance checks |

---

## Sub-Tasks

### Sub-Task 1 — Maven build scaffold (`demo/pom.xml`)

**Intent:** Create the `demo/pom.xml` so the sub-project compiles, runs both entry points, and executes tests — all without touching the existing Ant build.

**Expected Outcomes:**
- `mvn compile` succeeds once source files exist.
- `mvn test` runs JUnit 5 tests via Surefire.
- `mvn javafx:run` launches `DemoApp`.
- `mvn exec:java -Dexec.mainClass=poc.DemoConsoleApp` runs the console app.

**Todo List:**
1. Create `demo/pom.xml`:
   - `groupId: poc`, `artifactId: rpms-poc`, `version: 1.0-SNAPSHOT`
   - `maven.compiler.source` and `maven.compiler.target`: **23** (matches installed JDK)
   - `maven.compiler.enablePreview` left **false** (preview not needed for the demo)
   - Dependencies: `javafx-controls 24.0.1`, `javafx-fxml 24.0.1`, `junit-jupiter 5.10.3`
   - Plugins: `maven-compiler-plugin 3.13.0`, `maven-surefire-plugin 3.2.5` (JUnit 5 provider), `javafx-maven-plugin 0.0.8` with `mainClass: poc.ui.DemoApp`, `exec-maven-plugin 3.3.0`
2. Verify `mvn -f demo/pom.xml validate` passes before adding any source.

**Relevant Context:**
- Maven executable: `C:\Program Files\NetBeans-24\netbeans\java\maven\bin\mvn.cmd`
- JDK: 23.0.2 at `C:\Program Files\Java\jdk-23`
- JavaFX 24.0.1 is in Maven Central under `org.openjfx`
- `--enable-preview` is **not** required for the demo

**Status:** [ ] pending

---

### Sub-Task 2 — Domain layer: value objects + `VitalsAlertService`

**Intent:** Define the immutable data model and implement all eight alert threshold rules in one canonical location. This is the most critical sub-task — both interfaces depend on it.

**Expected Outcomes:**
- `PatientRecord`, `VitalsRecord`, `AlertResult` compile cleanly.
- `VitalsAlertService.evaluate()` returns `AlertResult` with named messages for each triggered rule.
- Service has no JavaFX imports and no I/O.
- Each of the eight private check methods has a Javadoc comment citing the corresponding method and line in `src/Authentication/Vitals.java`.

**Todo List:**
1. Create `PatientRecord.java` — Java record or final class: `String id`, `String name`, `int age`, `String gender`.
2. Create `VitalsRecord.java` — Java record or final class with exactly the 11 fields from `Vitals.java`: `int temperature`, `int systolicBP`, `int diastolicBP`, `int heartRate`, `int respiratoryRate`, `double oxygenSaturation`, `double bloodSugar`, `double height`, `double weight`, `int allergyCount`, `List<String> allergies`.
3. Create `AlertResult.java` — Java record or final class: `boolean hasAlert`, `List<String> alertMessages` (wrap in `Collections.unmodifiableList`).
4. Create `VitalsAlertService.java`:
   - Public method: `AlertResult evaluate(VitalsRecord v, PatientRecord p)`
   - Eight private check methods, each with Javadoc referencing source line in `Vitals.java` (see traceability table above)
   - Collect triggered messages; return `new AlertResult(!messages.isEmpty(), messages)`
   - Human-readable messages, e.g. `"Temperature 106 °F — HIGH (normal 95–103 °F)"`

**Relevant Context:**
- All eight rules are in `src/Authentication/Vitals.java` lines 66–79 (read and verified).
- BMI formula: `heightMeters = height * 0.3048; bmi = weight / (heightMeters * heightMeters)`; abnormal if `< 16 || > 40`.
- Allergy check: `allergyCount > 3 || allergies.contains("anaphylaxis") || allergies.contains("drug")`.

**Status:** [ ] pending

---

### Sub-Task 3 — Data layer: `PatientRepository` + `SyntheticPatientRepository`

**Intent:** Provide a swappable data-access contract and a synthetic implementation with fictional patients so no external service is needed.

**Expected Outcomes:**
- `PatientRepository` interface compiles.
- `SyntheticPatientRepository` returns 4 fictional patients.
- Patient data includes at least: one with fully normal vitals, one with high temperature only, one with low O2 saturation only, one with multiple simultaneous alerts.
- No database connection, no env-var lookup, no I/O.

**Todo List:**
1. Create `PatientRepository.java` (interface):
   - `List<PatientRecord> getAllPatients()`
   - `Optional<VitalsRecord> getLatestVitals(String patientId)`
2. Create `SyntheticPatientRepository.java` implementing `PatientRepository`:
   - Hard-code a `Map<String, PatientRecord>` and `Map<String, VitalsRecord>`.
   - Patient 1 — fully normal vitals (all values inside thresholds).
   - Patient 2 — temperature 107 °F (rule #1 triggers only).
   - Patient 3 — O2 saturation 88% (rule #5 triggers only).
   - Patient 4 — temperature 107, O2 88, heart rate 135 (rules #1, #3, #5 trigger).

**Relevant Context:**
- `PatientRecord` and `VitalsRecord` from Sub-Task 2.
- Normal reference values to use: temp 98, systolicBP 120, diastolicBP 80, heartRate 72, respiratoryRate 16, oxygenSaturation 97.0, bloodSugar 90.0, height 5.8 ft, weight 75 kg, allergyCount 1, allergies = ["pollen"].

**Status:** [ ] pending

---

### Sub-Task 4 — Application service layer: `PatientMonitoringService`

**Intent:** Provide a single façade that both `DemoController` and `DemoConsoleApp` call. Neither interface accesses the repository or the alert service directly.

**Expected Outcomes:**
- `PatientMonitoringService` compiles with no JavaFX imports.
- `getPatients()` returns `List<PatientRecord>`.
- `getPatientDetail(String id)` returns a `PatientDetail` (inner record or separate class) containing `PatientRecord`, `VitalsRecord`, and `AlertResult`.
- Swapping `SyntheticPatientRepository` for a future DB implementation requires changing only the constructor argument, not the interfaces.

**Todo List:**
1. Define `PatientDetail` — Java record: `PatientRecord patient`, `VitalsRecord vitals`, `AlertResult alert`.
2. Create `PatientMonitoringService.java`:
   - Constructor: `PatientMonitoringService(PatientRepository repo, VitalsAlertService alertService)`
   - `List<PatientRecord> getPatients()` — delegates to `repo.getAllPatients()`
   - `Optional<PatientDetail> getPatientDetail(String id)` — fetches vitals from repo, evaluates alert, wraps result

**Relevant Context:**
- `PatientRepository` and `VitalsAlertService` from Sub-Tasks 3 and 2.
- `DemoController` (Sub-Task 5) and `DemoConsoleApp` (Sub-Task 6) both receive `PatientMonitoringService` via constructor or `initialize()`.

**Status:** [ ] pending

---

### Sub-Task 5 — UI layer: `DemoView.fxml`, `demo.css`, `DemoController`, `DemoApp`

**Intent:** Build a presentation-ready JavaFX UI. The controller is thin: it calls `PatientMonitoringService` and updates labels. The CSS makes the normal/alert banner immediately legible without custom painting code.

**Expected Outcomes:**
- `DemoView.fxml` loads without errors via `FXMLLoader`.
- Left panel shows a `ListView` of patient names.
- Right panel shows all 11 vital readings as label pairs.
- Alert banner shows "✅ No alerts" with a green background when no rules fire.
- Alert banner shows "🚨 ALERT — Temperature, Heart Rate" (named metrics only) with a red/orange background.
- Selecting a different patient immediately refreshes both panels.
- No SQL, no `DatabaseManager`, no `Authentication.*` imports in the controller.

**Todo List:**
1. Create `demo.css` with at least:
   - `.root` — font family, background.
   - `.list-view` — border/padding.
   - `.vitals-label` — muted color for field names.
   - `.vitals-value` — slightly bolder for readings.
   - `.banner-ok` — green background, white text, padding, rounded corners.
   - `.banner-alert` — red/orange background, white text, same geometry.
   - `.section-header` — bold label above the vitals grid.
2. Create `DemoView.fxml`:
   - Root: `SplitPane` (dividerPosition ~0.3), `fx:controller="poc.ui.DemoController"`, stylesheet ref to `demo.css`.
   - Left pane: `VBox` with `Label` ("Patients") + `ListView<String>` `fx:id="patientListView"`.
   - Right pane: `VBox` with:
     - `Label` `fx:id="alertBanner"` (style classes applied dynamically).
     - `Label` `fx:id="patientNameLabel"` for the selected patient's name.
     - `GridPane` with `fx:id` on every value label: `tempLabel`, `bpLabel`, `heartRateLabel`, `rrLabel`, `o2Label`, `bsLabel`, `heightLabel`, `weightLabel`, `bmiLabel`, `allergyLabel`.
3. Create `DemoController.java`:
   - `@FXML` fields for all `fx:id`s above.
   - `initialize()`: instantiate `SyntheticPatientRepository`, `VitalsAlertService`, `PatientMonitoringService`; populate `patientListView`; add selection `ChangeListener`.
   - `showPatientDetail(PatientDetail)`: populate all vitals labels; set banner text and toggle style classes `.banner-ok` / `.banner-alert`; show metric names from `alertMessages` shortened (strip the numeric detail for the banner, keep full text in a tooltip or below the banner).
4. Create `DemoApp.java`:
   - Extends `Application`.
   - `start(Stage)`: load `/poc/ui/DemoView.fxml`, create `Scene(root, 960, 580)`, set title `"RPMS Patient Vitals — POC Demo"`, call `stage.show()`.
   - `main(String[])`: `launch(args)`.

**Relevant Context:**
- `MainFX.java` is the reference for the `FXMLLoader` / `Stage` pattern.
- CSS stylesheet loaded via `scene.getStylesheets().add(getClass().getResource("/poc/ui/demo.css").toExternalForm())` or directly in the FXML `stylesheets` attribute.

**Status:** [ ] pending

---

### Sub-Task 6 — Console entry point: `DemoConsoleApp`

**Intent:** Demonstrate that the same `PatientMonitoringService` and `VitalsAlertService` business logic runs without JavaFX, confirming that UI and logic are truly decoupled.

**Expected Outcomes:**
- `mvn -f demo/pom.xml exec:java -Dexec.mainClass=poc.DemoConsoleApp` prints all patients, then for each prints vitals and alert status.
- Output format clearly shows which rules fired.
- No JavaFX classes imported or referenced.

**Todo List:**
1. Create `DemoConsoleApp.java` in `poc` (not `poc.ui`):
   - `main(String[])` method only.
   - Instantiate `SyntheticPatientRepository`, `VitalsAlertService`, `PatientMonitoringService`.
   - Loop: for each patient, call `getPatientDetail(id)`, print name + vitals + alert status.
   - Use `System.out.println` only — no Scanner, no threading.

**Relevant Context:**
- `PatientMonitoringService` from Sub-Task 4.
- No JavaFX dependency — this class must compile and run without `javafx-controls` on the classpath. (Maven scope is `compile` for the demo, so it will be on classpath, but the class must not call any JavaFX API.)

**Status:** [ ] pending

---

### Sub-Task 7 — JUnit 5 tests: `VitalsAlertServiceTest`

**Intent:** Provide deterministic, automated coverage of all eight legacy threshold rules. Every rule in the traceability table is covered by at least one test.

**Expected Outcomes:**
- `mvn -f demo/pom.xml test` exits `BUILD SUCCESS`, all tests pass.
- Tests have no JavaFX dependency — pure Java.
- Test class documents its relationship to `src/Authentication/Vitals.java` in a class-level Javadoc comment.

**Todo List:**
1. Create `VitalsAlertServiceTest.java` in `demo/src/test/java/poc/domain/`.
2. Add `@BeforeEach` helper that builds a `VitalsRecord` with all values inside thresholds (use the normal reference values from Sub-Task 3).
3. Write one `@Test` method per scenario:
   - `normalVitals_noAlert()` — all safe values → `hasAlert == false`, `alertMessages.isEmpty()`.
   - `highTemperature_triggersAlert()` — temp = 106 → `hasAlert`, message contains "Temperature".
   - `lowTemperature_triggersAlert()` — temp = 93 → `hasAlert`, message contains "Temperature".
   - `abnormalBloodPressure_triggersAlert()` — systolicBP = 190 → `hasAlert`, message contains "Blood Pressure".
   - `abnormalHeartRate_triggersAlert()` — heartRate = 140 → `hasAlert`, message contains "Heart Rate".
   - `abnormalRespiratoryRate_triggersAlert()` — respiratoryRate = 8 → `hasAlert`, message contains "Respiratory".
   - `lowOxygenSaturation_triggersAlert()` — oxygenSaturation = 88.0 → `hasAlert`, message contains "Oxygen".
   - `highBloodSugar_triggersAlert()` — bloodSugar = 250.0 → `hasAlert`, message contains "Blood Sugar".
   - `abnormalBMI_triggersAlert()` — height = 6.0 ft, weight = 180 kg (BMI ≈ 53) → `hasAlert`, message contains "BMI".
   - `anaphylaxisAllergy_triggersAlert()` — allergyCount = 1, allergies = ["anaphylaxis"] → `hasAlert`, message contains "Allergy".
   - `multipleAlerts_allMessagesReported()` — temp = 106, oxygenSaturation = 88.0 → `alertMessages.size() >= 2`.
4. Use `assertFalse` / `assertTrue` / `assertThat` with descriptive failure messages.

**Relevant Context:**
- `VitalsAlertService` from Sub-Task 2.
- JUnit 5 declared in `pom.xml` (Sub-Task 1).

**Status:** [ ] pending

---

### Sub-Task 8 — `demo/README.md`

**Intent:** Ensure a fresh clone can run the demo without tribal knowledge. Documents the exact Maven executable path since `mvn` is not on PATH by default.

**Expected Outcomes:**
- `demo/README.md` contains exact copy-pasteable commands.
- A developer can follow the README and reach a running window or console output.

**Todo List:**
1. Create `demo/README.md` with sections:
   - **Prerequisites**: JDK 23+ (installed), Maven (NetBeans-bundled or standalone 3.8+), no MySQL/env vars.
   - **Maven on this machine**: note that `mvn` may need to be invoked as `& "C:\Program Files\NetBeans-24\netbeans\java\maven\bin\mvn.cmd"` or add to PATH.
   - **Run the JavaFX demo**: `mvn -f demo/pom.xml javafx:run`
   - **Run the console demo**: `mvn -f demo/pom.xml exec:java -Dexec.mainClass=poc.DemoConsoleApp`
   - **Run tests**: `mvn -f demo/pom.xml test`
   - **Architecture overview**: one paragraph naming the four layers and pointing to source folders.
   - **Traceability**: short table of eight rules with source-file references.
   - **Acceptance checks**: copy of the list at the bottom of this plan.

**Relevant Context:**
- Maven path verified: `C:\Program Files\NetBeans-24\netbeans\java\maven\bin\mvn.cmd`
- `bob_sessions/` screenshots are captured manually; do **not** generate a Markdown summary as a substitute.

**Status:** [ ] pending

---

## Risks and Dependencies

| Risk | Mitigation |
|---|---|
| `mvn` not on PATH | README documents the full NetBeans Maven path; commands use the full path form |
| JavaFX 24.0.1 not yet cached in local Maven repository | Maven downloads from Central on first run; if offline, copy JARs from the local SDK. Document both options in README |
| JDK 23 `--enable-preview` flag | Demo `pom.xml` does **not** set `--enable-preview`; no preview features used |
| FXML controller class not found at runtime | `DemoView.fxml` must use fully-qualified `poc.ui.DemoController`; resource at `/poc/ui/DemoView.fxml` must match Maven resource directory |
| Cross-project classpath contamination | `demo/` is a standalone Maven project; it does not reference the Ant project's classpath or any machine-specific library paths |
| Legacy `Vitals.java` changes invalidating tests | The eight rules are extracted verbatim with Javadoc citations; any future upstream change is visible during code review |
| `bob_sessions/` requirement | Screenshots captured manually by the developer during implementation; do **not** auto-generate Markdown as substitute |

---

## Implementation approach

Implement as **one consolidated Agent task** (not seven separate sessions) to stay within the Bobcoin budget. The sub-tasks above are ordered for sequential implementation within that single session. The agent reads this plan file at the start and works through sub-tasks 1 → 8 in order, running `mvn compile` and `mvn test` as gates between sub-tasks.

---

## Acceptance Checks

- [ ] `mvn -f demo/pom.xml test` exits `BUILD SUCCESS`, all 11 tests pass.
- [ ] `mvn -f demo/pom.xml javafx:run` opens the window without exceptions.
- [ ] Patient list shows 4 fictional names.
- [ ] Selecting a patient with normal vitals shows "✅ No alerts" with a **green** banner (`.banner-ok` CSS class).
- [ ] Selecting a patient with abnormal vitals shows "🚨 ALERT — Temperature, Heart Rate" (or applicable names) with a **red/orange** banner (`.banner-alert` CSS class).
- [ ] Selecting a different patient immediately refreshes both the vitals panel and the alert banner.
- [ ] `mvn -f demo/pom.xml exec:java -Dexec.mainClass=poc.DemoConsoleApp` prints vitals and alert status for all 4 patients.
- [ ] `DemoController.java` contains no SQL, no `DatabaseManager` reference, and no `Authentication.*` import.
- [ ] `PatientMonitoringService.java` contains no JavaFX import.
- [ ] `VitalsAlertService.java` contains no JavaFX import and no I/O.
- [ ] All eight legacy rules from `Vitals.java` are documented with source-line citations in `VitalsAlertService.java`.
- [ ] No MySQL connection is attempted at any point.
- [ ] `demo/README.md` exists with working copy-pasteable commands.
- [ ] `bob_sessions/` directory contains at least one manually captured screenshot (not auto-generated).
