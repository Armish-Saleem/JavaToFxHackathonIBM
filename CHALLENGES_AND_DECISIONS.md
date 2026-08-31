# Challenges and Decisions

## Architecture mismatch

Console flows are sequential (`Scanner`/`System.out`); JavaFX is event-driven. The solution was to keep controllers thin and move reusable behavior into application/domain services.

## Generic-AI context loss

File-by-file prompting loses distant dependencies and database assumptions. The decision was to create reusable project metadata and a workflow map before bounded implementation tasks.

## Duplication and controller growth

The attempted dual-interface path accumulated overloads, console redirection, and mixed responsibilities in a 3,332-line `MainController`. The demo uses a console adapter and JavaFX adapters over the same services instead of duplicating rules.

## Database coupling

`DatabaseManager` is called directly by many legacy classes. The public proof of concept therefore uses repository interfaces and synthetic in-memory implementations; it does not pretend to be connected to production MySQL.

## Security sanitization

The public copy excludes real credentials and personal data. Demo accounts and records are fictional, in-memory fixtures only. No clinical or production-security claim is made.

## Runtime FXML defect

Compilation and packaging did not catch a runtime `FXMLLoader` error caused by bare `ColumnConstraints` children. Bob fixed the FXML by nesting them under the `columnConstraints` property element. This is why the workflow includes a desktop launch gate.

## Scope decision

The hackathon verifies a representative four-role workflow and maps the remaining work. The coverage matrix reports 13 Verified, 1 Migrated, 22 Partially Migrated, and 2 Legacy Only workflows—38 total. It does not claim full RPMS migration.

## Legacy inconsistencies

The conflicting blood-sugar thresholds and patient/doctor switch fall-through remain findings in `src/`; they were not silently changed.
