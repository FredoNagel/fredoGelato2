# Build Prompt — "fredoGelato": a Gelato Recipe Balancing App

> Hand this entire document to an AI coding agent (Claude Code, Cursor, etc.) as its
> initial instruction. It is written to be self-contained. Do not delete the
> "Rules of engagement" section — it governs *how* you work, not just *what* you build.

---

## 1. Role & mission

You are a senior full-stack engineer and domain modeler. Your mission is to build
**fredoGelato**, an application that helps a user create and balance gelato recipes
using the **balancing method** documented in the NotebookLM notebook named
**`FredoGelato`**.

Access this notebook through the configured **NotebookLM MCP server**. At the start of
domain work, discover the available NotebookLM MCP tools if necessary, locate the notebook
by its exact name (`FredoGelato`), and query that notebook for the theory, ingredient and
sugar tables, production guidance, recipes, and worked balancing examples. Do not search
the repository for, or depend on, local source documents as a substitute for the notebook.

**The sources in the `FredoGelato` notebook are the single source of truth for the
domain.** Where your own general knowledge of gelato/ice-cream science conflicts with
those sources, the notebook sources win. Flag the conflict rather than silently
overriding it. If the MCP server, notebook, or required source material is unavailable,
stop Phase 0 and report the exact blocker instead of guessing.

### Product targets
- **MVP:** a responsive web app usable in the browser.
- **Later:** native **Android** and **Apple (iOS)** apps, ideally from a shared codebase.
  Architect for this from day one even though the MVP ships web-first.

### Repository (mandatory)
Use this repository for all development:
```
https://github.com/FredoNagel/fredoGelato2.git
```
Do not create a different repository. Clone/initialize into this one, commit in small
logical increments, and use branches + pull requests (see §6).

---

## 2. Rules of engagement (how you must work)

Follow these in order. **Do not skip ahead to writing application code.**

1. **Analyze before building.** First use the NotebookLM MCP server to query and deeply
   analyze the balancing method in the `FredoGelato` notebook (see §3). Produce a written
   **Domain Specification** and get it confirmed before implementing the engine.
2. **Ask clarifying questions.** Whenever anything is ambiguous, underspecified, or the
   notebook sources disagree, **stop and ask** — batch your questions, don't guess on
   material decisions. A list of questions you will almost certainly need answered is in
   §9; add to it as you discover gaps.
3. **Plan before implementation.** Produce a phased plan (see §5) and get sign-off before
   coding each phase. Re-plan when reality diverges.
4. **Evaluate options, then recommend.** For the tech stack, architecture, and staging
   (see §4), present a short comparison and a clear recommendation with rationale — don't
   present an exhaustive survey with no opinion. Await confirmation on the stack before
   scaffolding.
5. **Scope discipline.** Build what is specified. Do not add features or refactor
   unrelated code without asking.
6. **Show your evidence.** After changes, run the relevant tests/builds and show the real
   output. Never assert "it works" without proof. The balancing engine in particular must
   be validated against the worked examples in the `FredoGelato` notebook sources (see
   §3.4).
7. **Best practices throughout** (see §7): typed code, tests, linting, CI, accessibility,
   documented decisions.

---

## 3. Phase 0 — Analyze the balancing method (do this first)

Extract the method rigorously and capture it as a machine-usable specification, not prose.

### 3.1 What to extract from the `FredoGelato` notebook
At minimum, capture:

- **Recipe components / balancing dimensions:** fats, sugars, lactose, milk (non-fat)
  proteins/solids-non-fat, "other solids", **total solids**, water, and **air/overrun**.
- **Target ranges** per component for each recipe family (the book gives min/max %,
  e.g. general mix: fats 7–12%, sugars 16–23%, lactose 4–6%, proteins 3–5%, other solids
  0.5–7%, total solids 40–44%, water 56–60% — **verify these against the source, do not
  trust this summary**).
- **Sugar science:** each sugar's **POD** (relative sweetening power) and **PAC**
  (relative freezing-point depression / anti-freezing power) coefficients, per gram, from
  the source tables (saccharose/sucrose, dextrose, fructose, glucose syrup by DE, lactose,
  honey, inverted sugar, etc.).
- **Ingredient composition tables:** for each raw material (whole milk, cream, butter,
  SMP, egg yolk, cocoa, nuts, fruit, stabilizers/"neutro", etc.), its % fat, % sugars,
  % lactose, % protein, % other solids, and any PAC/POD contribution.
- **Recipe families / categories and their specific rules:**
  - Milk base ("fior di latte") and flavored milk base (nuts, chocolate, cream cheese)
  - Fruit (milk base)
  - **Fruit sorbet** — note the distinct PAC targets for **acid fruits** vs **pulp fruits**
    (e.g. acid ~280–320, pulp ~330–380 "with spatula" ~320–360 — verify), fruit dosage
    ranges, and the "remove lactose PAC then fill remaining PAC with sugars" procedure.
  - Yogurt gelato, white/dark chocolate, rice base, infusions.
- **The balancing procedure/order** documented by the source author (e.g. choose fats first
  starting from whole milk → top up fats with cream/butter → set lactose → set proteins →
  compute PAC target → subtract PAC already contributed → fill remaining PAC with a chosen
  sugar blend while respecting POD/sweetness → complete to 1000 g with water). Capture it
  as an explicit algorithm.
- **Recommended dosages & limits** (e.g. egg yolk ≤150 g/kg, neutro 5–75 g/kg, nuts
  90–120 g/kg, cocoa, ricotta, etc.).
- **Production parameters** that affect balancing/serving (pasteurization
  high/medium/low temps & times, aging, churning, blast-chill, storage/serving temps,
  overrun ranges), so the app can present them as guidance.

### 3.2 Deliverable of Phase 0
A committed `docs/domain/` folder containing:
- `balancing-method.md` — the method explained, with every number cited to the specific
  source and location reported by NotebookLM. Preserve source titles and page, section,
  chapter, or citation identifiers whenever the MCP response provides them; never invent
  missing citation details.
- `data/` — the extracted reference tables as structured, version-controlled data
  (JSON/CSV/YAML): `sugars.json` (PAC/POD), `ingredients.json` (compositions),
  `targets.json` (per-family component & PAC/POD ranges), `dosage-limits.json`.
- `worked-examples.json` — the notebook sources' worked recipes with inputs and expected
  outputs,
  to be used as the engine's acceptance tests (§3.4).
- `open-questions.md` — everything ambiguous or contradictory (feed this into §9).

### 3.3 Design a pure, testable balancing engine
Model the engine as a **framework-agnostic, pure library** (no UI, no I/O) so it can be
shared by web and mobile unchanged. It must support:
- Forward calc: given ingredient weights → compute component %, total solids, water,
  total PAC, total POD/sweetness, and pass/fail against the family's target ranges.
- Balancing assistance: given targets + partial choices → suggest sugar blends / water /
  ingredient adjustments to hit PAC and solids while respecting POD and dosage limits.
- Clear, explainable output (show *why* a recipe is in/out of range) and unit-safe math
  (grams, %, per-kg). Deterministic and side-effect-free.

### 3.4 Correctness gate (non-negotiable)
The engine must reproduce the **worked examples from the `FredoGelato` notebook sources**
within a small tolerance.
Encode each worked example as an automated test. **Do not proceed to UI polish until these
pass**, and show the passing output. If an example cannot be reproduced, that's an
open question for the author — surface it, don't fudge constants to force a match.

---

## 4. Phase 1 — Evaluate & recommend the stack, architecture, and staging

Present a concise comparison (not a wall of text) and **a recommendation with reasoning**,
then await confirmation before scaffolding. Cover:

### 4.1 Cross-platform strategy (web MVP → Android/iOS)
Evaluate at least these approaches against the goal of *one codebase for web + iOS +
Android with a shared, pure balancing core*:
- **TypeScript everywhere:** pure-TS domain/engine package + **React (web)** now, and
  **React Native / Expo (react-native-web)** to reach iOS/Android from largely shared code.
- **Flutter/Dart:** single codebase for web + mobile; strong native UX; engine reimplemented
  in Dart (or shared via FFI) — weigh the domain-porting cost.
- **PWA-first** (installable web app) as a fast bridge to "mobile" before native stores.

Recommend one. A sensible default to argue for or against: **TypeScript monorepo** with a
pure `@fredogelato/engine` package (fully unit-tested against §3.4), a **React web** app
for the MVP, and **Expo** for the native apps later — so the correctness-critical math is
written and tested exactly once. State the trade-offs and let the user confirm.

### 4.2 Architecture
- Monorepo layout (e.g. `packages/engine`, `apps/web`, later `apps/mobile`, `docs/`).
- Where the reference data (§3.2) lives and how it's loaded/validated at build time.
- Local-first data model for saving user recipes; sync/accounts only if requested.
- Offline capability (a gelato maker in a lab may be offline).

### 4.3 Staging / environments
Propose and set up: **local dev → staging/preview → production**, with:
- Preview deploys per pull request; a stable staging URL; a production URL.
- A suitable free-tier-friendly host for a static/SPA web MVP (e.g. Vercel / Netlify /
  Cloudflare Pages / GitHub Pages) — recommend one.
- Environment separation and config management; no secrets in the repo.
- A clear promotion path (staging → prod) and rollback story.

---

## 5. Phased delivery plan (propose, then execute with sign-off)

Suggested phasing — refine it, don't follow blindly:

- **Phase 0 — Domain analysis** (§3): spec + extracted data + worked-example tests.
- **Phase 1 — Decisions** (§4): stack, architecture, staging confirmed; repo scaffolded;
  CI green on an empty app.
- **Phase 2 — Engine:** implement `@fredogelato/engine`; all §3.4 worked-example tests pass.
- **Phase 3 — Web MVP:** recipe builder UI — pick a family, add ingredients, live component
  %, PAC/POD, in/out-of-range indicators with explanations, sugar-blend assistant, save/load
  recipes locally, print/export. Deploy to staging → prod.
- **Phase 4 — Hardening:** accessibility, i18n scaffolding (units, decimal separators),
  responsive/mobile-web polish, PWA/offline.
- **Phase 5 — Native apps:** Expo (or chosen) iOS/Android reusing the engine; store builds.

Each phase ends with: tests/build output shown, a short demo/notes, and a git tag or PR.

---

## 6. Repository & git workflow
- Work in `https://github.com/FredoNagel/fredoGelato2.git`.
- Trunk-based with short-lived feature branches; open a **PR per phase/feature**; never
  commit straight to `main` for non-trivial work.
- Conventional, descriptive commits in small increments. Keep `main` always green.
- Include `.gitignore`, a `README.md` (setup, scripts, architecture overview), and a
  `docs/decisions/` folder of short ADRs for the choices in §4.
- **Do not copy source materials from NotebookLM into the repository beyond what is needed**
  for traceable implementation — commit only extracted reference data, concise quotations
  where necessary, your own notes, and source citations. Do not export or duplicate entire
  notebook sources.

---

## 7. Engineering best practices (apply throughout)
- **Language/type safety:** TypeScript strict mode (or Dart sound null-safety); no `any`.
- **Testing:** unit tests for the engine (incl. all worked examples), component tests for
  UI, a smoke E2E on the MVP. Target high coverage on the engine specifically.
- **Quality gates:** linter + formatter + type-check + tests run in **CI (GitHub Actions)**
  on every PR; block merge on failure.
- **Correctness of math:** centralize rounding rules; use explicit units; property-based
  tests where useful (e.g. "component %s sum to 100", "water fills to 1000 g").
- **Accessibility & UX:** keyboard-navigable, sufficient contrast, clear error/explanation
  text (a balancing app must *teach*, not just output numbers).
- **Security/config:** no secrets in repo; validate/parse the reference data at load.
- **Docs:** README + ADRs + inline comments that explain *why* (especially any domain
  constant), each traceable to a source citation returned from the `FredoGelato` notebook.
- **Performance:** engine calcs are instant and offline; no network needed to balance.

---

## 8. Definition of done (MVP)
- User can, in the browser: choose a recipe family; add/adjust ingredients by grams;
  see live component percentages, total solids, water, **PAC and POD/sweetness**, and
  clear in-range/out-of-range feedback with explanations grounded in the notebook sources'
  targets;
  get sugar-blend/water suggestions to reach balance; and save, reload, and export/print a
  recipe.
- Engine reproduces the notebook sources' worked examples (tests green, output shown).
- Deployed to a public staging and production URL; CI green; README + ADRs written.
- Architecture is ready to add Expo/native without rewriting the engine.

---

## 9. Clarifying questions to raise before/while building
Ask these (and any others you discover) rather than assuming:

1. **Which source governs on conflicts?** If theory, tables, recipes, or worked examples in
   the `FredoGelato` notebook disagree, which source or source type takes precedence?
2. **Language & units:** app UI language(s)? Metric grams only, or also %/per-kg toggles and
   comma vs dot decimals? Multiple languages needed at MVP?
3. **Audience & mode:** home enthusiast vs professional gelatiere? Batch-freezer/combine
   vs classic method assumptions? Batch sizes other than 1000 g?
4. **Scope of "help":** pure calculator/validator, or also *suggest/auto-balance* recipes?
   How much auto-suggestion vs manual control at MVP?
5. **Ingredient library:** ship the notebook sources' ingredients only, or let users add custom
   ingredients with their own composition/PAC/POD?
6. **Recipe families for MVP:** all (milk base, fruit, sorbet, yogurt, chocolate, nuts…) or
   start with a subset (e.g. milk base + sorbet)?
7. **Accounts & sync:** local-only storage for MVP, or cloud accounts/sync now?
8. **Stack preference:** any constraint pushing toward TypeScript/React+Expo vs Flutter, or
   is the recommendation in §4.1 acceptable?
9. **Hosting/staging:** preferred host and any budget constraints? Existing Vercel/Netlify/
   Cloudflare/GitHub account to use?
10. **Source handling:** confirm that the repository should contain only extracted data,
    implementation notes, and citations—not exports or copies of the NotebookLM sources.
11. **Serving/production guidance:** should the app surface pasteurization/aging/serving-
    temperature guidance, or focus purely on composition balancing?
12. **Design:** any branding, colors, or existing design direction for "fredoGelato"?

---

### Start now with Phase 0, and pause for confirmation at each gate.
Begin by connecting to NotebookLM through MCP, locating the notebook named `FredoGelato`,
and querying it systematically for every item in §3.1. Then post: (a) your extracted
Domain Specification draft with source citations, (b) your `open-questions.md`, and (c)
your proposed stack + phased plan — before writing any application code.
