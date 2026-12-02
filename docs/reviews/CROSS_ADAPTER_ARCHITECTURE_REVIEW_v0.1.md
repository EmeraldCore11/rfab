# RFAB Cross-Adapter Architecture Review — v0.1

**Status:** Review complete — findings and recommendations recorded  
**Review date:** 2026-12-01  
**Branch:** `Architecture-documentation`  
**Scope:** Adapter specification template and React, Vue, and Angular adapter drafts v0.1  
**Authority:** Advisory review only. No adapter, standard, profile, or generator behavior is approved by this document.

## 1. Executive assessment

The three drafts share a sound direction: use official framework scaffolds, preserve native conventions, avoid unnecessary dependencies, keep browser-delivered configuration public, and require non-destructive generator behavior.

They are not yet ready to serve as generator implementation contracts. Their current level of detail is uneven, and several choices remain unresolved. Most importantly, the adapters describe different kinds of reference targets:

- React + Vite is a client-rendered SPA assembled from a build tool and separately selected application libraries.
- Vue + Vite is the official Vue SPA scaffold path, with project capabilities selected through create-vue prompts.
- Angular CLI creates and manages a framework workspace with its own configuration, generators, and default conventions.

This is a valid framework-adaptive approach, but the generator must treat each adapter as a distinct integration, not as three interchangeable directory templates.

**Recommendation:** retain the three framework targets, but separate the universal generator contract from each adapter's scaffold invocation and native project transformation rules.

## 2. Cross-adapter comparison

| Concern | React reference candidate | Vue reference candidate | Angular reference candidate |
|---|---|---|---|
| First target | React + TypeScript + Vite SPA | Vue 3 + TypeScript + Vite SPA | Angular CLI application |
| Official scaffold | Vite React TypeScript template | create-vue | Angular CLI `ng new` |
| Application framework layer | User selects router/data tools; consider framework path for production requirements | Vue Router and Pinia are optional scaffold selections | Angular Router and framework services |
| Source organization | Flexible React application layout | Vue SFC / Composition API conventions | Angular CLI workspace and `src/app` conventions |
| State guidance | Local React state/context first; library only if justified | Vue reactivity/composables; Pinia when justified | Signals/component state/services; external store only if justified |
| Unit testing | Not finalized in draft | Vitest option in create-vue | Current Angular CLI default is Vitest |
| E2E testing | Not selected | create-vue offers provider choices | Separate decision |
| Configuration | Vite `VITE_` variables are public | Vite `VITE_` variables are public | Angular build configuration; browser-bundled values are public |
| Generator integration | Scaffold, then cautious additions | Prompt/option-driven official scaffold, then cautious additions | Prefer CLI options and Angular-native schematics/generators |

The table compares candidate implementation targets, not framework quality or capability.

## 3. Findings

### CA-01 — React target needs an explicit product-scope decision

**Severity:** High  
**Affected:** React adapter specification

The React documentation recommends starting new applications with a framework. It documents Vite as a valid build-tool path when the application's constraints justify building the application setup from scratch. A Vite SPA does not automatically provide routing, data loading/caching, server rendering, or other application-level capabilities.

The current React draft correctly labels Vite as a constrained SPA candidate, but the generator's intended React coverage remains ambiguous.

**Recommendation:** retain React + Vite only as a clearly named **React SPA reference target** for the first generator milestone. Document that it is not the default answer for every new React product. Treat React Router framework mode or another React framework as a separate future adapter target, not an unrecorded addition to this SPA adapter.

### CA-02 — Reference stacks are not yet versioned or reproducibly bounded

**Severity:** High  
**Affected:** All three adapter specifications

The drafts intentionally avoid unsupported version pins. However, they do not yet define a tested compatibility range, supported Node.js range, package manager policy, or exact scaffold version behavior.

Vue's current Quick Start gives explicit Node.js prerequisites and supports multiple package managers. Angular publishes framework/CLI compatibility and version support information. React's Vite instructions depend on the current Vite and Node.js requirements.

**Recommendation:** use a compatibility manifest per adapter with fields for framework, CLI/scaffold, runtime, TypeScript, package manager, test runner, and last verification date. Distinguish:
1. Officially documented compatibility.
2. RFAB-tested compatibility.
3. Unsupported / not yet checked.

Do not call a stack "supported" by RFAB until its acceptance checks have been executed and recorded.

### CA-03 — Scaffold option profiles are undefined

**Severity:** High  
**Affected:** Vue and Angular adapters; generator design

Vue's create-vue and Angular CLI both expose project choices that materially affect generated files, dependencies, and commands. The drafts do not yet define how the RFAB generator will handle these choices or how it will record them.

**Recommendation:** define a small set of generator inputs and defaults only after explicit owner review. Avoid selecting optional router, state, SSR, styling, or E2E dependencies silently. The generator must record the selected scaffold options and derive its next steps from the actual scaffold output.

### CA-04 — React acceptance commands are incomplete

**Severity:** Medium  
**Affected:** React adapter specification

The React draft mentions type checking, linting, unit testing, and build verification, but does not establish which scripts exist in the Vite scaffold and which RFAB would add. Vite transpilation/build success alone must not be represented as TypeScript type-check success.

**Recommendation:** define the required script contract separately from scaffold defaults. If RFAB adds scripts or dependencies, document exact file transformations, collision behavior, and tests. The React SPA target needs a routing/data-fetching decision or an explicit statement that these remain project-selected and outside the minimal generator baseline.

### CA-05 — Vue type-check behavior needs stronger precision

**Severity:** Medium  
**Affected:** Vue adapter specification

Vue's official TypeScript guidance explains that Vite's development server and bundler transpile TypeScript but do not perform type checking as part of that process.

**Recommendation:** require a separate type-check command in the RFAB Vue acceptance contract when TypeScript is selected, using the Vue-supported type-checking toolchain. Verify the actual script produced by the selected create-vue version before writing generator transformations.

### CA-06 — Angular scaffold and CLI integration needs an explicit safety boundary

**Severity:** High  
**Affected:** Angular adapter specification and future generator contract

Angular CLI manages workspace metadata and offers native generation mechanisms. Directly patching workspace files or manually creating Angular-specific artifacts creates avoidable compatibility and merge risks.

**Recommendation:** invoke Angular CLI with explicit options; prefer Angular-native generators/schematics for Angular artifacts where appropriate. RFAB should add its own clearly namespaced files and avoid rewriting Angular-managed files unless a separately tested transformation is explicitly approved.

### CA-07 — E2E testing and accessibility verification are not operationalized

**Severity:** Medium  
**Affected:** All three adapters

All drafts discuss tests and accessibility, but none defines a minimum executable E2E smoke test, browser matrix, accessibility automation boundary, or manual review record.

**Recommendation:** establish a universal acceptance intent (critical journey works, keyboard interaction is checked, automated accessibility checks run where feasible), then allow adapter-specific test tools. Do not require the same testing package in all frameworks.

### CA-08 — Generator non-destructive behavior is stated but not measurable

**Severity:** High  
**Affected:** All adapters and future generator contract

The drafts state that the generator should not overwrite native files or user content, but lack a complete conflict matrix, idempotence definition, and recovery behavior.

**Recommendation:** define a universal file-operation policy before implementation:
- New file with no collision: may create.
- Existing identical RFAB-managed file: report unchanged.
- Existing modified RFAB-managed file: preserve and report conflict.
- Existing non-RFAB file: preserve; never overwrite by default.
- Required modification to framework-managed file: refuse unless a separately approved, tested patch operation exists.
- Partial failure: report every completed action and leave user files intact.
- Re-run: must not duplicate content or silently reset prior changes.

### CA-09 — Public configuration guidance is sound but needs framework-specific examples

**Severity:** Medium  
**Affected:** All adapters

The drafts correctly warn that browser-delivered configuration is public. However, a universal configuration interface must not pretend that every framework/build tool has the same environment-variable prefix or runtime configuration behavior.

**Recommendation:** keep the universal standard at the principle level. Each adapter should document its own public configuration mechanism, build-time/runtime behavior, validation strategy, and secret boundary.

## 4. Recommended universal requirements

The following are recommended common requirements for the future generator contract. They are recommendations from this review, not accepted RFAB requirements.

1. Detect the project/framework before writing.
2. Use official framework scaffolds instead of copying hand-built framework skeletons.
3. Preserve native project structure and metadata.
4. Ask or accept explicit inputs for optional capabilities.
5. Never install optional libraries without a recorded selection.
6. Never put secrets in browser-delivered files.
7. Keep generated RFAB files clearly identifiable and documented.
8. Make generation repeatable and non-destructive.
9. Support a preview/dry-run before file changes.
10. Provide clear logs, exit status, and recovery guidance.
11. Verify the actual scaffold output instead of assuming a fixed file tree.
12. Record adapter/toolchain versions and the selected scaffold options.

## 5. Recommended framework-specific boundaries

### React
- Keep the first target limited to client-rendered React + TypeScript + Vite.
- Do not present it as the universal recommended way to start a React application.
- Leave router, data-fetching, styling, and state libraries optional unless a named RFAB project profile selects them.
- Add a dedicated type-check command to the verified script contract.
- Treat framework-based React targets as separate future adapter profiles.

### Vue
- Use create-vue as the source of the initial project scaffold.
- Preserve its Composition API / Single-File Component conventions.
- Make TypeScript, Router, Pinia, Vitest, E2E, lint, and formatting selections explicit.
- Require separate TypeScript checking; do not rely on Vite transpilation alone.
- Preserve the package manager selected by the user.

### Angular
- Use Angular CLI to create and manage the workspace.
- Preserve CLI defaults and generated workspace configuration unless explicit project choices alter them.
- Use Angular-native generators where appropriate.
- Treat `angular.json`, package manifests, lockfiles, and application bootstrap files as protected.
- Derive testing commands from the actual configured runner.

## 6. Decisions required before generator specification

| Decision | Recommendation | Status |
|---|---|---|
| First React target | React + TypeScript + Vite SPA only | Proposed |
| React framework-based target | Separate future profile/adapter | Proposed |
| First Vue target | Vue + TypeScript + create-vue + Vite | Proposed |
| First Angular target | Angular CLI + TypeScript | Proposed |
| Package manager | Detect/preserve existing; for new project require explicit choice or documented default | Proposed |
| Optional routing/state/E2E | User-selected; no silent installation | Proposed |
| RFAB folder additions | Minimal, namespaced, and adapter-specific | Proposed |
| File collision policy | Preserve existing content; no overwrite by default | Proposed |
| Dry-run | Required before writes | Proposed |
| Supported versions | Declare only after reproducible validation | Proposed |

No decision in this table is accepted merely by appearing here.

## 7. Adapter readiness checklist

An adapter should not be treated as generator-ready until all items below have evidence:

- [ ] Reference application type and exclusions are explicit.
- [ ] Official scaffold command and options are recorded.
- [ ] Supported Node.js/runtime range is recorded.
- [ ] Framework, CLI, TypeScript, and package-manager compatibility is documented.
- [ ] Clean scaffold has been created on a supported environment.
- [ ] Install, dev-server, type-check, test, and production-build commands have passed.
- [ ] Expected native structure has been recorded from a real scaffold.
- [ ] RFAB additions and all modified files are enumerated.
- [ ] Collision, repeat-run, and failure-recovery tests have passed.
- [ ] Windows / PowerShell behavior has been verified if Windows is supported.
- [ ] Limitations and untested combinations are disclosed.

## 8. Review conclusion and next sequence

**Conclusion:** The adapter direction is coherent, but the specifications are not yet implementation-ready.

Recommended next sequence:

1. Review and explicitly decide the reference-target and generator-input recommendations in Section 6.
2. Revise each adapter specification to include the selected options, compatibility manifest, exact script contract, and file-operation boundaries.
3. Create and validate one clean reference project per adapter using the official scaffold.
4. Record test evidence and actual generated layouts.
5. Write the universal generator requirements and safety specification.
6. Review and approve the specifications before modifying the existing PowerShell generator.

No project was scaffolded, no packages were installed, no tests were run, and no generator code was changed as part of this review.

## 9. Official references consulted

- React — Creating a React App: https://react.dev/learn/creating-a-react-app
- React — Build a React App from Scratch: https://react.dev/learn/build-a-react-app-from-scratch
- Vue — Quick Start: https://vuejs.org/guide/quick-start.html
- Vue — TypeScript: https://vuejs.org/guide/typescript/overview.html
- Vue — Tooling: https://vuejs.org/guide/scaling-up/tooling.html
- Angular — CLI `ng new`: https://angular.dev/cli/new
- Angular — Testing: https://angular.dev/guide/testing
- Angular — Releases: https://angular.dev/reference/releases

## 10. Change history

| Version | Date | Change | Status |
|---|---|---|---|
| 0.1 | 2026-12-01 | Initial cross-adapter review | Review complete; recommendations not approved |
