# Challenges and Learnings

This is the concise learning summary; the fuller decision record is in [Challenges and decisions](CHALLENGES_AND_DECISIONS.md).

- **Context loss:** Generic AI prompting can miss cross-file dependencies, so Bob's reusable metadata became the shared source of truth.
- **Architecture mismatch:** Sequential `Scanner`/`System.out` flows needed event-driven JavaFX adapters, not pasted console methods.
- **Duplication:** Overloads and mixed responsibilities had accumulated in the 3,332-line `MainController`; shared application/domain services keep both interfaces consistent.
- **Database coupling:** The 1,210-line `DatabaseManager` is called widely. Repository interfaces make the public proof safe and swappable.
- **Security:** The public demo uses only fictional in-memory data and disposable demo accounts.
- **Runtime discovery:** Compilation/package did not catch the FXML `ColumnConstraints` placement error; a desktop launch gate found and fixed it.
- **Scope discipline:** Legacy inconsistencies were documented, not silently changed; remaining workflows stay explicitly partial or legacy-only.
