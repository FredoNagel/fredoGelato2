# ADR 0001: Platform, architecture, and staging proposal

- Status: Proposed — awaiting approval
- Date: 2026-07-19
- Decision owners: FredoGelato project author and implementation team

## Context

The MVP is a browser application, but the balancing engine must later run on web, Android, and iOS without duplicating correctness-critical math. The app is local-first and must work offline. Phase 0 source conflicts also require reference data to be validated and versioned independently of UI code.

## Cross-platform options

| Option | Strengths | Costs / risks | Fit |
| --- | --- | --- | --- |
| TypeScript engine + React web + Expo/React Native later | One language and one pure engine across all targets; strong web MVP tooling; Expo can consume the same package | Web and native UI components are not automatically identical; accessibility/navigation need platform-specific work | **Recommended** |
| Flutter/Dart | One UI toolkit across web and native; consistent rendering and strong native performance | Domain engine would be Dart, web bundle/semantics differ from DOM-first React, and the current web-first target gets less-native browser ergonomics | Viable if native UX is the overriding priority |
| PWA-first only | Fastest installable/offline web bridge; no app-store toolchain for MVP | Does not by itself satisfy later native-store/native-integration goals; may still need Expo or wrappers | Use as Phase 4 delivery capability, not the core architecture |

## Proposed decision

Use a TypeScript monorepo:

```text
apps/
  web/                  React + Vite browser MVP
  mobile/               Expo app added only in Phase 5
packages/
  engine/               pure TypeScript; no framework, DOM, storage, or network
  reference-data/       schemas, validation, versioned approved data
  shared-types/         add only if real cross-package contracts justify it
docs/
  domain/
  decisions/
```

Use strict TypeScript, pnpm workspaces, React/Vite for the web shell, Vitest for engine and component units, Testing Library for UI behavior, Playwright for one smoke flow, ESLint, and Prettier. These dependencies are proposals; none should be installed until this ADR is approved.

Do not add Turborepo/Nx initially. Workspace scripts are sufficient at MVP scale, and avoiding another orchestration layer keeps configuration and dependency surface small. Revisit only if build graph or caching becomes a measured problem.

## Engine boundary

`@fredogelato/engine` will be a deterministic library with plain typed inputs/outputs. It must not import React, browser APIs, Expo, storage, network clients, or environment configuration. Reference data enters as validated input so tests can pin a specific data version. Raw and rounded outputs remain separate.

## Reference data

Keep approved runtime copies in `packages/reference-data`, derived from the Phase 0 records in `docs/domain/data`. Validate at build time with an explicit schema. A build must fail for duplicate IDs, impossible percentages, unresolved selected candidates, dangling worked-example references, or missing dimensions required by an enabled family.

The docs remain the traceable extraction record; runtime data contains only explicitly approved values and citations. This prevents provisional/OCR-conflicted records from becoming accidental constants.

## Local-first persistence and offline

- Store recipes and custom ingredients locally in IndexedDB through a narrow repository interface.
- Include schema version and migrations from the first persisted version.
- Provide JSON import/export and print-friendly output as the backup/transfer path.
- Add a service worker/web app manifest in Phase 4 after core behavior is stable.
- Do not add accounts, sync, backend, analytics, or secrets in the MVP unless explicitly requested.

The storage interface lets Expo later supply a native implementation without changing the engine.

## Environments and hosting

Recommend Cloudflare Pages for the static SPA:

- Local: Vite dev server and local browser storage.
- PR preview: one immutable/branch-updated preview per pull request.
- Staging: a stable `staging` branch alias or staging subdomain.
- Production: `main` production deployment plus custom domain when available.

Current Cloudflare documentation says Pages creates a unique preview URL for GitHub pull requests and a stable alias per branch. Its current Free plan documents 500 builds/month, unlimited active preview deployments, up to 20,000 files per site, and free/unlimited static-asset requests. It also documents production rollback support. These limits are sufficient for a static MVP but should be rechecked at deployment time. Sources: [preview deployments](https://developers.cloudflare.com/pages/configuration/preview-deployments/), [Free-plan limits](https://developers.cloudflare.com/pages/platform/limits/), [Pages overview and rollbacks](https://developers.cloudflare.com/pages/), and [static asset pricing](https://developers.cloudflare.com/pages/functions/pricing/).

Netlify is the strongest alternative when its review UI or deploy-context model is preferred; its official docs provide PR deploy previews plus stable branch deploys. [Netlify deploy overview](https://docs.netlify.com/deploy/deploy-overview/)

Vercel remains straightforward for React, but its free Hobby terms currently restrict use to personal/non-commercial activity. That may not fit a future commercial gelato product without a paid plan. [Vercel terms, Hobby Plan](https://vercel.com/legal/terms)

## Promotion and rollback

1. Feature branch opens a PR; CI and preview must pass.
2. Merge to `staging` for a stable acceptance URL.
3. Promote the same reviewed commit to `main` through a PR.
4. Production deploys only from `main`.
5. Roll back by redeploying the last known-good immutable deployment; also revert the offending commit so Git and production agree.

Environment-specific configuration must be public build configuration only for the static MVP. Any later secret belongs in the host's encrypted environment store, never in Git. Reference-data version must be visible in the app build.

## Consequences

- Correctness-critical math is written and tested once.
- Web MVP remains DOM-native and accessible.
- Expo native work is delayed until the web contract is proven.
- Some UI logic/layout will still be platform-specific; “shared codebase” does not mean forcing every visual component to be universal.
- Cloudflare account connection, domains, staging, and production are external changes and require explicit authorization in the deployment phase.
