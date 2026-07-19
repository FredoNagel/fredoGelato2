# FredoGelato phased delivery plan

Status: **Proposed — Phase 0 is the only authorized implementation scope**

Each phase uses a short-lived branch and pull request, runs its relevant quality gates, records demo/verification notes, and is tagged only after approval. Re-plan if source decisions or product scope change.

## Phase 0 — Domain analysis (current)

Deliver the cited method, structured provisional tables, worked fixtures, open questions, and this decision proposal. Validate JSON and links, commit on `docs/phase-0-domain`, then stop for author confirmation.

Exit gate:

- Author answers the high-priority source/arithmetic questions.
- Author identifies the authoritative worked examples and tolerance.
- Part 2 visual values selected for runtime use are manually verified.
- Stack/architecture/staging proposal is accepted or amended.

## Phase 1 — Repository and empty application quality gates

After approval, scaffold pnpm workspaces, strict TypeScript packages, React/Vite web shell, test/lint/format/type-check scripts, and GitHub Actions. Add schema validation for a small approved reference-data slice. No balancing assistant or polished UI yet.

Verification: install lockfile reproducibly; lint, type-check, unit tests, and production build pass locally and in CI; empty application is keyboard-accessible and deployable to a preview.

## Phase 2 — Pure balancing engine

Implement unit types, ingredient/reference validation, forward calculations, range explanations, explicit rounding, and deterministic suggestion primitives. Start with only approved families/data. Encode the approved worked examples as tests and retain source-print comparisons separately from correct-math expectations.

Verification: focused unit/property tests, high engine coverage, every approved fixture within its agreed tolerance, invalid/incomplete source records fail clearly. Do not begin UI polish while this gate is red.

## Phase 3 — Web MVP

Build the recipe workflow: choose family/service style, edit arbitrary batch size and ingredients, see live grams/percent/PAC/POD/solids/water, understand range failures, request explainable sugar/water adjustments, save/load locally, manage custom ingredients if approved, export/import JSON, and print.

Verification: component tests for loading/error/empty/invalid states; keyboard and screen-reader checks; one Playwright smoke flow from new recipe to saved/exported recipe; staging acceptance before production.

## Phase 4 — Hardening and PWA

Complete accessibility audit, responsive/mobile-web polish, locale-aware numbers and i18n scaffolding, service worker/offline install, persistence migrations, recovery behavior, and performance checks.

Verification: offline smoke test, Lighthouse/accessibility checks, supported-browser matrix, import/export migration tests.

## Phase 5 — Native apps

Add Expo only after the engine and persistence contracts are stable. Reuse the engine/reference packages and implement native navigation/storage/sharing/printing adapters. Prepare store builds only with explicit authorization and account details.

Verification: Android and iOS development builds, shared fixture suite, native accessibility checks, signed release checklist. Store submission remains a separate approval gate.
