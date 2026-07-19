# fredoGelato

fredoGelato is planned as a browser-first gelato recipe balancing application with a pure cross-platform calculation engine.

The repository is currently at the Phase 0 decision gate. No application or engine has been scaffolded. The domain draft and provisional reference data are in [`docs/domain`](docs/domain/), the proposed architecture is in [`docs/decisions`](docs/decisions/), and the proposed phases are in [`docs/delivery-plan.md`](docs/delivery-plan.md).

Do not treat the extracted JSON as production constants yet. Records explicitly preserve source conflicts, incomplete compositions, arithmetic errors, and NotebookLM traceability limits. Engine work begins only after the blocking questions in [`docs/domain/open-questions.md`](docs/domain/open-questions.md) are answered.

## Current verification

Phase 0 verification parses every JSON file and checks documentation links and Git state. Build, lint, type-check, and application tests do not exist until the stack proposal is approved.
