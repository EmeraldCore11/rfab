# RFAB Angular Adapter Specification

**Status:** Revised draft — not approved or generator-ready  
**Version:** 0.2  
**Supersedes for review:** v0.1 (retained as historical draft)  
**Reference target:** Angular CLI + TypeScript application

## 1. Purpose and scope
Define an idiomatic RFAB mapping for applications created and managed by Angular CLI. The Angular workspace, CLI configuration, and framework conventions are authoritative. Do not impose React/Vue folder structures.

## 2. Reference stack and compatibility manifest
| Concern | Candidate | Policy / status |
|---|---|---|
| Framework | Angular | Target selection |
| Language | TypeScript | Framework-native |
| Scaffold/build | Angular CLI | Proposed baseline |
| Runtime | Node.js range compatible with selected Angular version | Must be verified |
| Package manager | Preserve selected package manager; npm may be initial candidate | Decision pending |
| Routing | Angular Router | Explicit scaffold option |
| State | Signals, component state, services | No external store by default |
| Unit tests | Runner configured by selected CLI version | Detect actual configuration |
| E2E | Separate tool | User-selected / open |
| Styling | CSS default candidate; Sass/SCSS/Tailwind optional | User-selected |
| SSR | Excluded from first reference target unless explicitly added as a separate profile | Scope boundary |

The compatibility manifest must record Angular and CLI versions, TypeScript, Node.js, package manager, test runner, scaffold options, OS, and verification date. Use Angular's official compatibility table when selecting supported combinations; record RFAB test results separately.

## 3. Scaffold contract
Candidate scaffold:
```powershell
ng new <project-name>
```
The generator must use current documented Angular CLI options and capture the user's choices. It must not assume that option names, defaults, generated filenames, or test runners remain constant across CLI releases.

Avoid requiring a globally installed CLI unless the selected installation strategy is reproducible and tested. The invocation strategy (global, npx, or another documented mechanism) remains an implementation decision.

## 4. Native workspace and RFAB mapping
Angular CLI owns workspace metadata, application bootstrap, build/test targets, and Angular-specific generation conventions.

Preserve:
- `angular.json`
- `package.json` and lockfiles
- `tsconfig*`
- `src/main.*`, app config/bootstrap files
- CLI-managed assets, environments, routes, and test configuration

Feature organization should follow the current Angular style guide and actual CLI output. Feature areas belong within the Angular application source structure (commonly under `src/app/`); do not create React/Vue-style `src/features` as a universal rule.

## 5. Capability mapping
| RFAB concern | Angular-native mapping | Baseline status |
|---|---|---|
| Composition | Standalone components and application configuration | Framework convention |
| Features | Feature-oriented components, routes, services, and tests | Recommended |
| Shared UI | Components, directives, and pipes with clear APIs | As needed |
| State | Component state/signals and services | No external store by default |
| Routing | Angular Router | User-selected scaffold option |
| API/data | Injected services and Angular HTTP facilities | Guidance |
| Forms | Template-driven or reactive forms by complexity | Project choice |
| Errors | Explicit HTTP/navigation/rendering failure states | Guidance |
| Accessibility | Semantic HTML, keyboard/focus management, labels, automated + manual checks | Acceptance concern |
| Security | Use platform protections appropriately; authorization remains server-side | Required principle |
| Configuration | Angular build/runtime configuration; browser-delivered values are public | Required warning |
| Tests | CLI-configured unit test runner; E2E separately selected | Acceptance concern |

## 6. Scripts and test contract
Do not hardcode commands from memory. Inspect the generated workspace and record actual CLI targets and package scripts.

Acceptance outcomes:
1. Dependencies install successfully.
2. CLI development server starts and app renders.
3. Configured unit tests pass using the actual runner.
4. Production build succeeds.
5. Type checking is explicitly verified as part of the selected build/test workflow; do not infer a standalone type-check script unless one exists.
6. E2E smoke test passes if E2E tooling is selected.
7. Accessibility automated checks and manual keyboard/focus review are recorded.

## 7. Dependency and configuration policy
Use Angular CLI's compatible framework package set. Do not independently pin Angular packages to incompatible versions. Do not add NgRx or other state libraries automatically.

Anything embedded in browser assets is public. Do not store server secrets in Angular environment files or browser configuration.

## 8. Protected files and generator boundary
Protected by default:
- `angular.json`
- `package.json`, lockfiles
- TypeScript configuration
- Bootstrap, application config, routes, and source files
- CLI-managed test/build configuration

Prefer Angular CLI generators/schematics for Angular-native additions where appropriate. RFAB may add new, namespaced documentation or metadata files if no collision exists. Do not patch workspace configuration unless a separately specified, approved, tested patch operation exists.

## 9. Acceptance evidence
Record clean CLI scaffold, exact CLI options and tool versions, native file manifest, install/serve/test/build outcomes, E2E/accessibility evidence where selected, RFAB diff, repeat-run, collision, interrupted-run recovery, and Windows / PowerShell results if supported.

## 10. Open decisions
- Exact Angular/CLI/Node.js/TypeScript support matrix.
- Reproducible CLI invocation strategy.
- E2E test tool.
- Whether routing, SSR, stylesheet, and test runner options form a named RFAB profile or remain user choices.
- How Angular-native generator/schematic integration is exposed safely.

## 11. Official references
- Angular Installation: https://angular.dev/installation
- Angular CLI setup: https://angular.dev/tools/cli/setup-local
- Angular `ng new`: https://angular.dev/cli/new
- Angular version compatibility: https://angular.dev/reference/versions
- Angular style guide: https://angular.dev/style-guide
- Angular testing: https://angular.dev/guide/testing
