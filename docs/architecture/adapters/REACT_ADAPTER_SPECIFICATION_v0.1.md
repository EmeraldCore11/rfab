# RFAB React Adapter Specification

**Status:** Research-backed draft — not approved  
**Version:** 0.1  
**Reviewed:** 2026-12-01  
**Reference stack candidate:** React + TypeScript + Vite (client-rendered SPA)  
**Scope note:** This is a constrained RFAB generator target, not a claim that Vite is the recommended setup for every React application.

## 1. Purpose and scope
Define an idiomatic React mapping for RFAB and a first, bounded generator target. The adapter is for browser-based client-rendered single-page applications. It does not currently target React Native, server components, or full-stack React frameworks.

React's official documentation currently recommends starting new apps with a framework. It also documents starting from scratch with a build tool such as Vite when constraints justify that approach. RFAB therefore treats React + Vite as an explicit SPA reference profile, with framework-based React adapters left as future candidates.

## 2. Reference stack candidate
| Concern | Candidate | Status |
|---|---|---|
| UI framework | React | Selected for adapter scope |
| Language | TypeScript | Candidate default |
| Build/dev server | Vite | Candidate |
| Package manager | npm | Initial generator default; alternatives later |
| Routing | None by default; add React Router when routing is required | Decision pending |
| State | React component state/context first; external store only when justified | Guidance |
| Tests | Vitest + React Testing Library; browser E2E tool TBD | Not validated |
| Styling | CSS Modules or plain CSS; no mandated UI kit | Guidance |
| Lint/format | ESLint + Prettier candidate | Not validated |

## 3. Scaffold and setup
Candidate command, subject to a fresh dry-run and validation:
```powershell
npm create vite@latest <project-name> -- --template react-ts
```
Then:
```powershell
cd <project-name>
npm install
npm run dev
```
Vite's official guide lists `react-ts` as a scaffold template and documents the standard dev/build/preview scripts. Commands and Node.js compatibility must be rechecked at implementation time.

## 4. Layout policy
The Vite/React scaffold remains authoritative for its entry points and configuration. RFAB should add only clearly namespaced documentation and optional architecture folders after detecting the scaffold. Candidate feature organization:
- `src/features/<feature>` for cohesive feature-owned UI and logic.
- `src/shared/` only for genuinely cross-feature reusable code.
- `src/app/` for application composition, providers, and top-level routing only if the project needs it.

These are recommendations, not hard requirements. Do not generate empty folders or duplicate Vite configuration. Do not replace scaffold files.

## 5. RFAB concept mapping
- Composition: React root entry and top-level providers.
- Features: feature-owned components, hooks, tests, and local types.
- Shared capabilities: shared UI/utilities only after a second real consumer exists or reuse is clearly justified.
- State: local state by default; lift state to the narrowest common owner; context for cross-tree concerns; add a state library only for demonstrated needs.
- Routing: optional; select and document a router when multi-view navigation is required.
- API: isolate transport and API contracts from presentation; model loading, success, empty, and error states.
- Forms: use semantic HTML and explicit validation; form library optional.
- Errors: component boundaries for render failures plus explicit async error handling.
- Accessibility: semantic elements, keyboard operation, visible focus, labels, and automated checks plus manual review.
- Security: never treat client-side checks as authorization; validate and authorize on trusted server boundaries.
- Configuration: Vite client-exposed variables use the `VITE_` prefix and are public. No secrets in `VITE_*`.
- Tests: test observable behavior and critical user journeys, not implementation details alone.

## 6. Dependencies
Keep the runtime baseline minimal. Do not add routing, global state, UI kits, data-fetching libraries, or form libraries automatically unless the selected project profile requires them and the choice is documented. Lockfile and package manager must be preserved once present.

## 7. Acceptance checks (not yet executed)
1. Scaffold a clean React + TypeScript Vite app.
2. Install dependencies using the declared package manager.
3. Start the dev server and verify the app renders.
4. Run type checking (must be explicitly configured if scaffold does not provide a dedicated script).
5. Run lint and unit tests when configured.
6. Produce a production build.
7. Verify RFAB additions do not overwrite native files.
8. Verify a second generator run detects existing RFAB files and does not overwrite user edits.

## 8. Generator safety
The generator must not silently replace `package.json`, lockfiles, Vite config, source entry files, or existing RFAB files. It must detect collisions, report them, support dry-run, and leave a recoverable state on failure. No automatic package installation unless the user explicitly selects it.

## 9. Known limitations / open decisions
- This adapter does not yet address Next.js, React Router framework mode, SSR, SSG, or React Server Components.
- Decide routing baseline and E2E test tool.
- Confirm TypeScript, lint, formatting, and test scripts against generated current scaffold.
- Verify current supported Node and package-manager versions before pinning.
- No project has been scaffolded or tested as part of this documentation draft.

## 10. Official references
- React: Creating a React App — https://react.dev/learn/creating-a-react-app
- React: Build a React App from Scratch — https://react.dev/learn/build-a-react-app-from-scratch
- Vite: Getting Started — https://vite.dev/guide/
- React Testing Library — https://testing-library.com/docs/react-testing-library/intro/
