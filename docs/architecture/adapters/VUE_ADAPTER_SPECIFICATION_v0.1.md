# RFAB Vue Adapter Specification

**Status:** Research-backed draft — not approved  
**Version:** 0.1  
**Reviewed:** 2026-12-01  
**Reference stack candidate:** Vue 3 + TypeScript + Vite + create-vue

## 1. Purpose and scope
Define an idiomatic Vue mapping for RFAB and a first browser SPA generator target. The adapter uses Vue's official project scaffolding tool and preserves Vue's Single-File Component conventions. SSR and meta-framework targets are outside this first draft.

## 2. Reference stack candidate
| Concern | Candidate | Status |
|---|---|---|
| Framework | Vue 3 | Candidate |
| Language | TypeScript | Candidate default |
| Scaffold | create-vue | Official scaffold |
| Build/dev server | Vite | Official Vue quick-start path |
| Package manager | npm | Initial generator default |
| Routing | Vue Router, optional by app needs | Official ecosystem library |
| State | component/composable state; Pinia when shared app state warrants it | Guidance |
| Unit tests | Vitest | Optional scaffold selection |
| E2E tests | Playwright / Cypress / Nightwatch | Select per project |
| Styling | component-scoped CSS; preprocessor optional | Guidance |

## 3. Scaffold and setup
Official Vue quick-start currently documents:
```powershell
npm create vue@latest
```
Select a project name and the options appropriate to the project, including TypeScript, Vue Router, Pinia, Vitest, E2E tooling, ESLint, and Prettier. Then:
```powershell
cd <project-name>
npm install
npm run dev
```
The official examples use Composition API and `<script setup>`. Current Node.js prerequisites are documented by Vue and must be rechecked when implementing the generator.

## 4. Layout policy
Preserve the structure produced by create-vue. RFAB may recommend feature-oriented organization where useful, but must not impose React-specific assumptions or relocate Vue scaffold files. Candidate concepts:
- `src/features/<feature>/` for feature-owned views, components, composables, and tests.
- `src/shared/` for genuinely cross-feature shared code.
- `src/router/` only when Vue Router is selected.
- `src/stores/` only when Pinia or another explicit store solution is selected.
- `src/composables/` for reusable Composition API logic that is not feature-private.

These are adaptable conventions, not mandatory empty directories.

## 5. RFAB concept mapping
- Composition: Vue app creation and root component; use plugins/provides deliberately.
- Features: group related views, components, composables, and tests by feature where appropriate.
- Shared UI: reusable components with documented public props/events.
- State: local reactive state first; composables for reusable logic; Pinia for shared state with meaningful lifecycle/coordination needs.
- Routing: Vue Router only when navigation requirements justify it.
- API: keep network access and response mapping outside presentational components.
- Forms: semantic HTML, explicit validation, accessible errors and status messages.
- Errors: handle rejected async work explicitly; provide route/view-level failure states.
- Accessibility: semantic markup, keyboard behavior, focus management, labels, and manual assistive-technology review.
- Security: treat all client input and client-side authorization as untrusted; enforce permissions on trusted server boundaries.
- Configuration: Vite client-exposed variables use `VITE_` and are public; never put secrets there.
- Tests: test user-observable component and workflow behavior.

## 6. Dependencies
Do not automatically select Pinia, Vue Router, UI libraries, or form libraries for every app. The create-vue prompts allow these capabilities to be selected explicitly. Preserve the generated package manifest and lockfile; add dependencies only through a documented, user-visible decision.

## 7. Acceptance checks (not yet executed)
1. Create a clean project using create-vue.
2. Confirm selected scaffold options and native project structure.
3. Install dependencies and start the dev server.
4. Run type checks (configure `vue-tsc` script where needed).
5. Run configured unit and E2E tests.
6. Produce a production build.
7. Confirm RFAB additions do not overwrite scaffold files or user content.
8. Confirm repeated generator execution is non-destructive.

## 8. Generator safety
Detect the Vue scaffold and existing package manager before proposing changes. Do not replace `package.json`, lockfiles, Vite config, `src/main.ts`, root component, router, or store files. Report conflicts and require explicit user choice before any overwrite. Support dry-run.

## 9. Known limitations / open decisions
- This draft targets Vue SPA + Vite, not Nuxt or other meta-frameworks.
- Decide default scaffold prompt selections for the RFAB generator.
- Define a minimal test baseline and E2E choice.
- Verify precise current toolchain compatibility before pinning.
- No Vue project has been scaffolded or tested as part of this draft.

## 10. Official references
- Vue Quick Start — https://vuejs.org/guide/quick-start.html
- Vue + TypeScript — https://vuejs.org/guide/typescript/overview.html
- Vue Tooling Guide — https://vuejs.org/guide/scaling-up/tooling.html
- Vue Router — https://router.vuejs.org/
- Pinia — https://pinia.vuejs.org/
- Vite Getting Started — https://vite.dev/guide/
