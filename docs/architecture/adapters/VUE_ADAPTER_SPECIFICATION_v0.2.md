# RFAB Vue Adapter Specification

**Status:** Revised draft — not approved or generator-ready  
**Version:** 0.2  
**Supersedes for review:** v0.1 (retained as historical draft)  
**Reference target:** Vue 3 + TypeScript + create-vue + Vite SPA

## 1. Purpose and scope
Define an idiomatic RFAB mapping for browser-based Vue applications scaffolded by the official create-vue workflow. The first target is a Vue SPA. Nuxt, SSR, and other meta-framework targets are outside this specification.

## 2. Reference stack and compatibility manifest
| Concern | Candidate | Policy / status |
|---|---|---|
| Framework | Vue 3 | Target selection |
| Language | TypeScript | Proposed baseline |
| Scaffold/build | create-vue + Vite | Proposed baseline |
| Runtime | Node.js meeting current Vue/Vite requirements | Verify and record |
| Package manager | Preserve create-vue/user selection | Proposed policy |
| Routing | Vue Router | Optional scaffold choice |
| Shared state | Pinia | Optional scaffold choice |
| Unit tests | Vitest | Optional scaffold choice |
| E2E | Playwright / Cypress / Nightwatch options as exposed by current scaffold | User-selected |
| Styling | CSS; optional preprocessor | User-selected |
| Lint/format | Current create-vue options | User-selected |

The compatibility manifest must record exact tested framework, scaffold, runtime, TypeScript, package manager, test runner, OS, options, and verification date. Official compatibility statements and RFAB-executed tests must be reported separately.

## 3. Scaffold contract
Candidate official scaffold invocation:
```powershell
npm create vue@latest
```
The generator must not rely on interactive prompt order remaining stable. It must validate current CLI-supported non-interactive options or use a documented interactive path that records the user's choices.

The generator must record choices for TypeScript, Router, Pinia, unit tests, E2E, lint/format, and styling where offered. Optional features must not be silently enabled. If a selected option changes the generated layout or scripts, the adapter must inspect and record the resulting output.

## 4. Native layout and RFAB mapping
Preserve create-vue output, Vue Single-File Components, Composition API, and the selected project options.

Optional conventions:
- `src/features/<feature>/`: cohesive feature-owned views, components, composables, and tests.
- `src/shared/`: genuinely cross-feature shared code.
- `src/composables/`: reusable cross-feature Composition API logic.
- `src/router/`: only when Vue Router is selected.
- `src/stores/`: only when Pinia or another store is selected.

These are guidance, not required empty directories. Do not move or rename scaffold files to match another framework's layout.

## 5. Capability mapping
| RFAB concern | Vue-native mapping | Baseline status |
|---|---|---|
| Composition | createApp, root component, deliberate plugin/provide setup | Required concept |
| Features | Views, components, composables grouped by feature | Recommended |
| Shared UI | Components with documented props/events | As needed |
| State | Local reactive state and composables; Pinia when justified | No Pinia unless selected |
| Routing | Vue Router | Optional |
| API/data | Data access outside presentational components; explicit request states | Guidance |
| Forms | Semantic HTML and accessible validation feedback | Guidance |
| Errors | Explicit async error handling and route/view failure states | Guidance |
| Accessibility | Semantic markup, keyboard/focus management, labels, automated + manual checks | Acceptance concern |
| Security | Trusted server authorization; client state is not an authorization boundary | Required principle |
| Configuration | Vite `VITE_` variables are public browser configuration | Required warning |
| Tests | Behavior-focused component/workflow tests | Acceptance concern |

## 6. Type-checking and scripts
Vite transpilation is not equivalent to TypeScript type checking. If TypeScript is selected, the acceptance contract must include a separate Vue-aware type-check command, commonly using `vue-tsc`, with the exact command verified against the generated scaffold.

Inspect the generated package manifest rather than assuming script names. Record and test:
- Install
- Development server
- Type check
- Unit/component tests, if selected
- E2E tests, if selected
- Production build

## 7. Dependency and configuration policy
Do not silently install Pinia, Vue Router, UI libraries, form libraries, or E2E tools. Use the user's explicit scaffold selections. Preserve the selected package manager and lockfile.

Vite `VITE_*` values are public. Never put secrets in client-exposed environment variables or browser bundles.

## 8. Protected files and generator boundary
Protected by default:
- `package.json` and lockfiles
- Vite configuration
- `index.html`
- `src/main.*`, root Vue component, router/store files
- Existing views, components, composables, tests, and config

Create only new RFAB-owned files without collisions. Existing files remain untouched unless a separately approved patch operation is defined and tested.

## 9. Acceptance evidence
A release candidate must include clean scaffold evidence, exact options and versions, resulting file manifest, install/dev/type-check/test/build outcomes, RFAB diff, repeat-run, collision, and interrupted-run recovery tests. Windows / PowerShell behavior must be tested if supported.

## 10. Open decisions
- Exact supported Node.js/Vue/Vite/create-vue/TypeScript versions.
- Whether generator invokes create-vue interactively or through validated CLI flags.
- Which scaffold options, if any, become a named RFAB project profile.
- E2E default, if any.
- Lint/format default, if any.

## 11. Official references
- Vue Quick Start: https://vuejs.org/guide/quick-start.html
- Vue TypeScript: https://vuejs.org/guide/typescript/overview.html
- Vue Tooling: https://vuejs.org/guide/scaling-up/tooling.html
- Vue Router: https://router.vuejs.org/
- Pinia: https://pinia.vuejs.org/
- Vite: https://vite.dev/guide/
