# RFAB React Adapter Specification

**Status:** Revised draft — not approved or generator-ready  
**Version:** 0.2  
**Supersedes for review:** v0.1 (retained as historical draft)  
**Reference target:** React + TypeScript + Vite client-rendered SPA  
**Scope boundary:** This is one bounded React target, not a universal recommendation for all React applications.

## 1. Purpose and scope
Define how RFAB concepts map to a client-rendered React single-page application built with Vite. The adapter does not target React Native, server rendering, React Server Components, or full-stack React frameworks.

React's official guidance recommends starting new applications with a framework in many cases and documents a from-scratch build-tool route where appropriate. The RFAB React SPA target is therefore explicitly limited. A future React framework adapter/profile requires separate specification and approval.

## 2. Reference stack and compatibility manifest
| Concern | Candidate | Policy / status |
|---|---|---|
| UI framework | React | Target selection |
| Language | TypeScript | Proposed baseline |
| Build/dev tool | Vite React TypeScript template | Proposed baseline |
| Runtime | Node.js version satisfying current Vite requirements | Must be verified and recorded |
| Package manager | npm as a possible initial default | Decision pending; detect/preserve existing projects |
| Routing | Not included in minimal baseline | User-selected capability |
| Data fetching/cache | Not included in minimal baseline | User-selected capability |
| State | React local state/context first | Guidance |
| Unit/component tests | Vitest + React Testing Library candidate | Must be verified |
| E2E | Not selected | Open decision |
| Styling | Scaffold CSS; no UI kit mandated | Guidance |
| Lint/format | ESLint / formatter selection pending | Open decision |

Every released adapter must publish a compatibility manifest containing exact tested versions, Node.js range, package manager and version, scaffold command/options, OS, test evidence, and verification date. Until those checks pass, compatibility is **unverified**, not supported.

## 3. Scaffold contract
Candidate scaffold invocation:
```powershell
npm create vite@latest <project-name> -- --template react-ts
```
This command is a candidate only. Before implementation, validate the current official command and Vite/Node.js requirements in a clean Windows environment.

The generator must:
- Check destination existence and whether it is empty.
- Ask for or receive an explicit project name and destination.
- Never delete or repurpose a non-empty directory.
- Invoke the official scaffold rather than copying a frozen framework skeleton.
- Capture scaffold output, exit code, selected package manager, and resulting package manifest.
- Avoid installing optional libraries without an explicit selection.

## 4. Native layout and RFAB mapping
The Vite scaffold owns its entry points and build configuration. RFAB must not force a cross-framework directory tree.

Optional conventions, only when the project warrants them:
- `src/features/<feature>/`: feature-owned components, hooks, tests, and types.
- `src/shared/`: genuinely shared code used across features.
- `src/app/`: composition, providers, and routing only when needed.

No empty architecture folders should be created merely to make the tree look standardized. The adapter must document each RFAB-created path and its purpose.

## 5. Capability and architecture mapping
| RFAB concern | React-native mapping | Baseline status |
|---|---|---|
| Composition | React root and provider composition | Required concept |
| Feature boundaries | Feature-owned modules/components/hooks | Recommended, project-scaled |
| Shared UI | Reusable components with clear props/contracts | As needed |
| State | Local state; lift to narrowest common owner; context for cross-tree concerns | No external store by default |
| Routing | A selected router | Optional, not silently installed |
| API/data | Isolated transport/data-access modules and explicit loading/error states | Guidance |
| Forms | Semantic controls and explicit validation | Guidance |
| Error handling | Render error boundaries plus explicit async error handling | Guidance |
| Accessibility | Semantic HTML, keyboard use, focus, labels, automated + manual checks | Acceptance concern |
| Security | Server-side validation/authorization; client checks are not security boundaries | Required principle |
| Configuration | Vite `VITE_` values are public browser configuration | Required warning |
| Tests | Behavior-focused unit/component and critical-flow tests | Acceptance concern |

## 6. Scripts and validation contract
The adapter must not assume scripts exist merely because a project uses Vite or TypeScript. It must inspect the generated `package.json` and record the actual scripts.

Required acceptance outcomes for a selected reference stack:
1. Dependency installation completes using the selected package manager.
2. Development server starts and the starter page renders.
3. A dedicated TypeScript check passes; Vite build success alone is not a type-check result.
4. Configured unit/component tests pass.
5. Production build passes.
6. E2E smoke test passes if an E2E tool was selected.
7. Accessibility checks and manual keyboard/focus review are recorded.

Exact commands are version-dependent and must be captured from a tested scaffold, not invented in advance.

## 7. Dependency and configuration policy
No router, state library, data-fetching client, UI kit, form library, or E2E package is mandatory in the minimal target. Add only after explicit selection and record the choice.

All `VITE_*` variables are client-exposed. They must contain no credentials, private keys, or server secrets. Private configuration belongs on a trusted server.

## 8. Protected files and generator boundary
Protected by default:
- `package.json` and lockfiles
- Vite configuration
- `index.html`
- `src/main.*` and root application files
- Existing source, test, configuration, and documentation files

RFAB may create new namespaced files when no collision exists. Any modification to an existing project file requires an explicit, separately specified patch operation with backup, diff preview, conflict detection, and tests. No force overwrite.

## 9. Adapter-specific acceptance evidence
A release candidate must include:
- Clean scaffold command and exact tool versions.
- Snapshot/list of native scaffold files.
- Install, dev, type-check, test, build results.
- RFAB file manifest and before/after diff.
- Repeat-run test.
- Collision and interrupted-run recovery tests.
- Windows / PowerShell test evidence if Windows is supported.

## 10. Open decisions
- Package manager policy for new projects.
- Router/data-fetching options and whether any named project profile selects them.
- Unit/component test baseline and E2E tool.
- Lint/format defaults.
- Exact supported Node.js/Vite/React/TypeScript ranges.
- Whether RFAB should provide a separate framework-based React target later.

## 11. Official references
- React: https://react.dev/learn/creating-a-react-app
- React from scratch: https://react.dev/learn/build-a-react-app-from-scratch
- Vite: https://vite.dev/guide/
- React Testing Library: https://testing-library.com/docs/react-testing-library/intro/
