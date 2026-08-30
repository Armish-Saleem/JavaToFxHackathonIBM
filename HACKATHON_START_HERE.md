# Console2FX Hackathon Working Context

## Starting point

This repository is a sanitized copy of a pre-existing Java OOP Remote Patient Monitoring console application and an earlier JavaFX migration attempt. The existing application is the sample/base; the IBM Bob-assisted migration workflow and new proof of concept are hackathon work.

The current GUI controller is 3,332 lines and mixes JavaFX UI code, database access, console input/output redirection, background threads, validation, CSV handling, and business rules. The project also uses machine-specific NetBeans library paths and has no automated tests.

## Developer-workflow problem

Moving a working console application to JavaFX is difficult when console input/output and business logic are tightly coupled. Unstructured cross-file changes can duplicate logic, lose context, and break behavior.

## Proof-of-concept scope

Build only one clean vertical slice:

1. Display fictional patients.
2. Select one patient.
3. Display that patient's latest vitals.
4. Clearly show whether the vitals contain an alert condition.

Do not migrate or rewrite the whole application.

## Working constraints

- Use only synthetic patient data.
- Do not call real email, SMS, or cloud services.
- Do not expose credentials or personal information.
- Preserve relevant `Vitals` abnormality rules unless a change is explicitly justified.
- Keep UI, business logic, and data access separated.
- Use the cycle: Explore -> Plan -> Implement -> Verify.
- Before editing, identify exact files, risks, success criteria, and runnable verification commands.
- Keep IBM Bob usage tightly scoped to conserve the 40-Bobcoin budget.

## Proof-of-concept success criteria

- A fresh clone has clear setup/run instructions.
- The selected vertical slice runs with synthetic/in-memory data and does not require MySQL, email, or Twilio.
- Vitals alert decisions are deterministic and covered by automated tests.
- The JavaFX controller for the new slice delegates business logic instead of duplicating it.
- Relevant IBM Bob task session summaries are captured in `bob_sessions/`.

## Security preparation already completed

- Hard-coded database, email, and Twilio credentials were replaced with environment-variable lookups.
- Compiled classes, private NetBeans settings, and the original coursework document were excluded from this working copy.
- Any previously exposed credential must still be rotated by its owner.

