# IBM Bob Usage

IBM Bob was used as the codebase-aware engineering agent throughout Console2FX.

## How Bob was used

1. **Exploration:** Bob inspected the sanitized RPMS, identified responsibilities and coupling hotspots, traced role workflows, database interactions, console I/O, and the canonical alert rules.
2. **Planning:** Bob produced a vertical-slice plan before implementation and constrained the work to relevant files and methods.
3. **Metadata generation:** Bob created `migration/PROJECT_CONTEXT.md`, `project-metadata.json`, `WORKFLOW_MAP.md`, `MIGRATION_COVERAGE.md`, and `CONSOLE_TO_FX_PLAYBOOK.md`.
4. **Implementation:** Bob created an independent Maven/JavaFX `demo/` module with authentication, shared repositories, application services, domain rules, thin controllers, and four role dashboards while leaving legacy `src/` unchanged.
5. **Parity and testing:** Bob added deterministic tests for login, role access, validation, vitals saving, alert evaluation, appointments, shared repository state, and console/service parity.
6. **Debugging:** Compile and package succeeded, but the first desktop launch exposed an FXML `ColumnConstraints` placement error. Bob diagnosed the `FXMLLoader` property syntax, corrected it, rebuilt, and restored the launch.
7. **Documentation:** Bob recorded traceability, setup commands, verification results, scope boundaries, and legacy inconsistencies without silently changing the original source.

## Why Bob was materially necessary

The migration problem crosses controllers, services, domain rules, persistence, console I/O, and four role dashboards. A file-by-file assistant can generate a screen but cannot reliably preserve the relationships of a 38-workflow system from temporary prompt context. Bob's reusable map made later tasks bounded and auditable: each task could select relevant methods, preserve shared behavior, run feedback checks, and update coverage.

## Evidence

The repository includes real Bob screenshots in [`../bob_sessions/`](../bob_sessions/), including the final task summary and consumption panel. The metadata files and code-grounded tests are the technical evidence. No Bobcoin saving or time-saving figure is claimed because no comparable benchmark was captured.

IBM watsonx.ai, watsonx Orchestrate, and external cloud services were not integrated into this proof of concept.
