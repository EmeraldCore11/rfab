# RFAB Angular Adapter Specification

**Status:** Research-backed draft — not approved  
**Version:** 0.1  
**Reviewed:** 2026-12-01  
**Reference stack candidate:** Angular CLI + TypeScript

## 1. Purpose and scope
Define an idiomatic Angular mapping for RFAB and a first Angular CLI generator target. Angular's workspace and CLI conventions are authoritative. This adapter must not impose a React/Vue-style folder layout.

## 2. Reference stack candidate
| Concern | Candidate | Status |
|---|---|---|
| Framework | Angular | Candidate |
| Language | TypeScript | Framework-native |
| Scaffold / build | Angular CLI | Official tooling |
| Package manager | npm | Initial generator default; CLI supports alternatives |
| Routing | Angular Router, selected at scaffold time when required | Candidate |
| State | Signals and service-level state; add external state tooling only if justified | Guidance |
| Unit tests | CLI-configured runner; current CLI reference lists Vitest as default | Verify per installed CLI |
| E2E tests | Separate tool, selection pending | Open decision |
| Styling | CSS by default; Sass/SCSS/Tailwind are scaffold choices | Optional |

## 3. Scaffold and setup
Official Angular documentation currently describes:
```powershell
npm install -g @angular/cli
ng new <project-name>
cd <project-name>
ng serve --open
```
The current CLI reference documents standalone APIs and strict mode as defaults, and exposes options for routing, SSR, stylesheet choice, and testing runner. The generator should use documented CLI options rather than manually constructing Angular internals. Avoid a global CLI dependency where a reproducible project-local or package-execution strategy can be validated.

## 4. Layout policy
Preserve Angular CLI output. The default app source resides under `src/`; workspace metadata such as `angular.json` remains at the workspace root. Use Angular's feature-oriented conventions and CLI generation tools. Candidate organization:
- Feature areas under `src/app/<feature>/`.
- Shared reusable UI under a carefully governed shared area only when needed.
- Core application services/providers in a small application-level area when justified.
- Assets and environments follow the current Angular CLI conventions.

The exact naming and layout should be checked against the current Angular style guide and scaffold output before generator implementation.

## 5. RFAB concept mapping
- Composition: standalone components and application configuration.
- Features: cohesive feature areas using Angular components, services, routes, and tests.
- Shared UI: reusable components/directives/pipes with clear public APIs.
- State: component state and signals first; services for shared state; external state libraries only for demonstrated requirements.
- Routing: Angular Router for routed applications; lazy-load feature routes where appropriate.
- API: inject services for HTTP and isolate transport contracts from views.
- Forms: select template-driven or reactive forms based on complexity; provide accessible validation feedback.
- Errors: explicit HTTP, navigation, and rendering failure states; central handlers only for cross-cutting policy.
- Accessibility: semantic HTML, keyboard support, focus management, labels, and manual assistive-technology review.
- Security: rely on Angular's platform protections but still validate inputs and enforce authorization server-side; do not trust browser-side role checks.
- Configuration: use Angular-supported configuration mechanisms; anything compiled into browser assets is public. Never embed secrets.
- Tests: unit/component tests through the configured runner; E2E tooling is a separate decision.

## 6. Dependencies
Use Angular CLI and framework packages in the versions it scaffolds as a compatible set. Avoid manually pinning individual Angular packages to mismatched versions. Do not add NgRx or other state libraries automatically. Preserve CLI workspace files and package manager lockfiles.

## 7. Acceptance checks (not yet executed)
1. Create a clean workspace using the supported Angular CLI.
2. Confirm standalone and strict defaults and selected routing/style/test options.
3. Install dependencies and run `ng serve`.
4. Run `ng test` with the configured test runner.
5. Run a production build using the workspace build target.
6. Run an E2E smoke test once a tool is selected.
7. Confirm RFAB additions do not overwrite `angular.json`, `package.json`, `src/main.ts`, app configuration, or user files.
8. Confirm repeat execution is non-destructive.

## 8. Generator safety
Prefer Angular CLI schematics/generators for Angular-native artifacts when appropriate. Do not hand-edit generated workspace metadata without a well-defined, tested transformation. Never use force-overwrite defaults. Detect workspace state, report collisions, support dry-run where possible, and preserve user changes.

## 9. Known limitations / open decisions
- Decide how the generator will invoke Angular CLI reproducibly on Windows.
- Confirm supported Node.js / Angular CLI / TypeScript compatibility matrix at implementation time.
- Decide E2E tool and exact commands.
- Validate current Angular style-guide conventions and scaffold output.
- No Angular project has been scaffolded or tested as part of this draft.

## 10. Official references
- Angular Installation — https://angular.dev/installation
- Angular CLI setup — https://angular.dev/tools/cli/setup-local
- Angular `ng new` reference — https://angular.dev/cli/new
- Angular version compatibility — https://angular.dev/reference/versions
- Angular style guide — https://angular.dev/style-guide
