# Verification

The following results were recorded for the independent `demo/` module on Windows with JDK 23, Maven 3.9.9 (NetBeans 24 bundle), and JavaFX 24.0.1.

```powershell
$env:JAVA_HOME = "C:\Program Files\Java\jdk-23"
& "C:\Program Files\NetBeans-24\netbeans\java\maven\bin\mvn.cmd" -f demo\pom.xml compile
& "C:\Program Files\NetBeans-24\netbeans\java\maven\bin\mvn.cmd" -f demo\pom.xml test
& "C:\Program Files\NetBeans-24\netbeans\java\maven\bin\mvn.cmd" -f demo\pom.xml exec:java
& "C:\Program Files\NetBeans-24\netbeans\java\maven\bin\mvn.cmd" -f demo\pom.xml package
& "C:\Program Files\NetBeans-24\netbeans\java\maven\bin\mvn.cmd" -f demo\pom.xml javafx:run
```

## Results

- Compile: `BUILD SUCCESS`.
- Tests: **55 tests, 0 failures, 0 errors, 0 skipped**.
- Console workflow: all 12 steps complete; the deterministic alert fixture produces exactly **Temperature** and **Oxygen** alerts, not Heart Rate.
- Package: `BUILD SUCCESS`; FXML and CSS are embedded in the JAR.
- FXML/controller paths: Login, Patient, Doctor, Manager, and Administrator views are wired and packaged.
- JavaFX: manually launched and visually verified on a Windows desktop, including the shared four-role workflow.
- Legacy safety: no files under `src/` were changed in the hackathon work.

## Test breakdown

| Suite | Tests |
|---|---:|
| `VitalsAlertServiceTest` | 11 |
| `AuthenticationServiceTest` | 8 |
| `VitalsValidationServiceTest` | 7 |
| `VitalsServiceTest` | 6 |
| `AppointmentServiceTest` | 23 |
| **Total** | **55** |

## Scope boundary

The demo is synthetic and in-memory. Signup, persistence across restarts, email/SMS reminders, and the remaining legacy workflows are not claimed as completed JavaFX migrations.
