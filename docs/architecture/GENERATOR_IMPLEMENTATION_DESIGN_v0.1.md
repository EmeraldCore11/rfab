# RFAB Generator Implementation Design

**Status:** Design draft v0.1 — incorporates accepted technical direction and first-release scope  
**Version:** 0.1  
**Date:** 2026-12-02  
**Repository workstream:** Architecture-documentation  
**Related documents:** Generator Requirements Specification v0.2; ADR-GEN-001; React, Vue, and Angular Adapter Specifications v0.2  
**Authority note:** This document is an engineering design proposal. It does not authorize implementation, execution of the existing starter-kit, package installation, or release.

## 1. Purpose

Define a practical, safe implementation blueprint for the future RFAB generator. The first release is intended to support two operations:

1. **Create a new project** using a supported framework's native scaffold, then add selected RFAB-owned artifacts.
2. **Add RFAB to an existing project** that passes a read-only compatibility assessment, then add selected RFAB-owned artifacts without rewriting framework-owned files.

The generator remains subordinate to the approved RFAB standard and the applicable approved adapter. It must not invent architecture policy or silently impose a framework-independent directory layout.

## 2. Decisions and constraints carried into this design

### 2.1 Accepted direction

The following decisions are treated as constraints:

- Initial runtime: PowerShell 7. Windows PowerShell 5.1 is not interchangeable.
- Scaffold execution: framework-native tooling, invoked through a shared process-runner boundary.
- RFAB manifest: `.rfab/manifest.json`.
- Managed artifact metadata: stable artifact ID, artifact version, project-relative path, SHA-256 content hash, and generator version.
- Drift: preserve and report; never silently overwrite.
- Initial write boundary: RFAB-owned files only. Do not patch framework-owned files.
- First release: both new-project creation and existing-project adoption.
- Existing-project adoption begins with read-only detection, compatibility assessment, and a preview. Writes require explicit approval after preview.

### 2.2 Not authorized

This design does not authorize:
- Editing or running the existing PowerShell starter-kit.
- Implementing generator modules or adapters.
- Installing packages or scaffolding a real project.
- Changing framework-owned files.
- Automatically merging user edits into new RFAB templates.
- Supporting untested framework, runtime, operating-system, or package-manager combinations.
- Merging this branch into `main`.

## 3. Product boundary and operating modes

| Mode | Purpose | Permitted before approval | Permitted after approval |
|---|---|---|---|
| `inspect` | Examine an existing project | Read-only detection and report | No writes; approval is not applicable |
| `plan` | Produce an actionable change plan | Read-only inspection and preview | No writes |
| `create` | Create a new project | Validate inputs and show scaffold plan | Run approved scaffold, then add selected RFAB files |
| `adopt` | Add RFAB to an existing project | Read-only inspection, compatibility report, file/manifest conflict preview | Create approved RFAB-owned files and manifest only |
| `verify` | Check a prior RFAB adoption | Read-only manifest/hash validation | No writes in the initial release |

A command may combine inspection and planning, but it must not combine planning with implicit execution. The user must be able to review the complete plan before the write phase.

## 4. Logical architecture

The implementation is divided into the following logical components. These are responsibility boundaries, not a mandatory physical folder layout.

| Component | Responsibility | Must not do |
|---|---|---|
| CLI / interaction | Parse commands, collect options, present summaries and approval prompts | Own framework-specific policy |
| Application orchestrator | Sequence the workflow and coordinate components | Bypass safety checks |
| Policy and capability resolver | Apply universal rules and resolve selected capabilities | Invent adapter support |
| Adapter registry | Locate a declared adapter and its version | Guess an adapter from weak evidence |
| Project detector | Read project markers and classify candidate framework | Execute project scripts or install packages |
| Compatibility assessor | Compare evidence with adapter support bounds | Treat detection as proof of tested compatibility |
| Planner | Produce deterministic actions, conflicts, and impact summary | Write files or run scaffolds |
| Process runner | Execute approved native scaffold commands with structured arguments | Accept arbitrary shell command strings from project input |
| Artifact catalog | Resolve selected RFAB templates and stable artifact IDs | Write to the project |
| Manifest service | Validate/read/update RFAB manifest data | Treat manifest entries as overwrite permission |
| Path and file safety service | Resolve paths, check containment, detect collisions and reparse points | Follow paths outside the approved root |
| File writer | Create approved RFAB-owned files and manifest | Modify framework-owned files |
| Validator | Run only explicitly selected and approved validation commands | Run arbitrary project scripts during inspection |
| Logger / report writer | Record decisions, actions, outcomes, and recovery guidance | Record secret values or unnecessary source contents |

### 4.1 Dependency direction

The CLI calls the orchestrator. The orchestrator coordinates universal services and adapter contracts. Adapters provide framework-specific detection, scaffold, and validation metadata. Universal services enforce common policy and safety. Adapters must not bypass universal path, collision, manifest, approval, or logging rules.

The artifact catalog is framework-neutral. Framework adapters may select or describe placement for artifacts, but the generator must not force React, Vue, and Angular into identical layouts.

## 5. Suggested PowerShell 7 solution layout

The following is a proposed module organization, not an implementation commitment. Names may change after detailed review.

```text
rfab-generator/
  src/
    Rfab/
      Rfab.psd1
      Rfab.psm1
      Public/
        Invoke-Rfab.ps1
      Private/
        Commands/
        Orchestration/
        Detection/
        Compatibility/
        Planning/
        Process/
        Files/
        Manifest/
        Validation/
        Reporting/
      Adapters/
        React/
        Vue/
        Angular/
      Catalog/
        Universal/
        React/
        Vue/
        Angular/
      Schemas/
        manifest.schema.json
  tests/
    Unit/
    Integration/
    Fixtures/
      React/
      Vue/
      Angular/
      Ambiguous/
      Unsupported/
  docs/
    user-guide/
    adapter-authoring/
  build/
```

Keep public commands small and stable. Internal functions should have one responsibility and should be testable without launching a framework scaffold. Do not create this structure until implementation is separately authorized.

## 6. Adapter contract

Each adapter is a versioned, declarative contract plus narrowly scoped functions where framework-specific behavior cannot be represented as data.

Minimum adapter metadata:

| Field | Meaning |
|---|---|
| `id` | Stable identifier such as `react-vite-spa` |
| `adapterVersion` | Version of the RFAB adapter contract implementation |
| `specificationVersion` | Version of the adapter specification it implements |
| `framework` | Framework name and supported application type |
| `detectionRules` | Required and supporting project markers |
| `supportBounds` | Tested framework, CLI, Node.js, TypeScript, package-manager, OS and PowerShell ranges |
| `scaffold` | Executable, argument vector, working-directory policy, expected output markers |
| `capabilities` | Supported optional features and selection rules |
| `artifactMappings` | RFAB artifact IDs and framework-appropriate destination paths |
| `validation` | Commands and expected outcomes for supported checks |
| `limitations` | Unsupported modes, known issues, and exclusions |

Required adapter operations (names illustrative):

- `Detect-Project`: return evidence and candidate classification; no writes or process execution.
- `Assess-Compatibility`: return supported, unsupported, or needs-review with reasons.
- `Build-ScaffoldPlan`: return structured executable/arguments and expected output markers.
- `Resolve-ArtifactPlan`: map selected RFAB artifacts to safe relative paths.
- `Build-ValidationPlan`: return declared checks, without executing them.

Universal services validate every adapter result. An adapter cannot authorize a path outside the project root or change the universal collision policy.

### 6.1 Initial adapter boundaries

- **React:** React + TypeScript + Vite client-rendered SPA only. Do not infer support for Next.js, Remix, React Native, SSR, or React Server Components.
- **Vue:** Vue 3 + TypeScript + create-vue + Vite SPA only. Nuxt and SSR are outside the initial target.
- **Angular:** Angular CLI + TypeScript workspace. Preserve Angular CLI conventions and workspace configuration. SSR is excluded unless separately specified and tested.

These are candidate adapter targets, not yet supported release claims. Exact version ranges and invocation strategies require evidence.

## 7. Existing-project detection and adoption

### 7.1 Read-only detection

Detection should inspect only known markers, initially including:
- Root package manifest and lockfiles.
- Framework and build-tool dependencies declared in the manifest.
- Framework-native configuration markers such as `vite.config.*` or `angular.json`.
- Recognized source entrypoints and framework-specific files.
- Existing `.rfab/manifest.json`, if present.

Do not execute `npm`, `npx`, `ng`, project scripts, build hooks, package lifecycle scripts, or arbitrary binaries during detection. Do not install dependencies. Do not make network requests as part of detection.

### 7.2 Detection result

The detector returns:
- Candidate adapter IDs.
- Evidence found, including relative paths and relevant package names/versions.
- Missing or contradictory evidence.
- Confidence classification: `high`, `medium`, or `ambiguous`.
- Compatibility assessment status, kept separate from detection confidence.

Detection confidence is not a security score and does not prove the project is healthy.

### 7.3 Adoption eligibility

Adoption may proceed only when:
1. Exactly one supported adapter is identified with sufficient evidence.
2. The project type is within that adapter's declared scope.
3. The installed toolchain is within a tested support range, or the user is clearly told that compatibility is unverified and the operation is blocked for the initial release.
4. The project root can be resolved safely.
5. The requested RFAB artifact destinations are safe and collision-free, or conflicts are explicitly excluded from the plan.
6. The manifest is absent or valid and supported.
7. The user reviews and approves the final plan.

If multiple frameworks are detected, the project is a monorepo, the project uses an unsupported meta-framework, or evidence conflicts, stop and request a more specific project target. Do not choose a root or subproject automatically.

### 7.4 Adoption write boundary

The first release may create:
- New RFAB-owned documentation and template files selected by the user.
- The `.rfab/` directory and `.rfab/manifest.json`, if absent and approved.

It must not edit:
- Framework source files or entrypoints.
- Package manifests or lockfiles.
- Framework/build/test configuration.
- Existing routes, components, services, stores, or test files.
- Existing user documentation.
- Existing files with colliding paths.

No automatic dependency installation occurs during adoption in the first release. No code injection or automatic import registration occurs.

### 7.5 Adoption workflow

1. User selects `adopt` and supplies a project path.
2. Resolve and validate the project root.
3. Run read-only detection.
4. Show detected adapter, evidence, support status, and limitations.
5. User selects RFAB artifacts and any optional documentation capabilities.
6. Build a deterministic plan with every target path, action, collision, and manifest consequence.
7. Display a preview and ask for explicit approval.
8. Revalidate root, manifest, and target paths immediately before writing.
9. Create only approved, collision-free RFAB-owned files.
10. Create or update the manifest according to the manifest policy.
11. Verify written hashes and produce a completion/recovery report.

If the project changes between preview and execution, invalidate the stale plan and require a new preview. Do not proceed on stale assumptions.

## 8. New-project workflow

1. Validate project name, destination, adapter, options, prerequisites, and target support.
2. Show the exact scaffold executable, argument list, working directory, expected network activity, and whether the scaffold installs dependencies.
3. Confirm the destination is empty or otherwise eligible under the new-project policy.
4. Build and display a plan before running the scaffold.
5. Require explicit approval.
6. Run the native scaffold through the process runner.
7. Validate expected framework-native markers and record actual tool versions/options.
8. Resolve RFAB artifact destinations against the newly created native layout.
9. Preview any RFAB file creation not already included in the approved plan; if the output differs materially, stop and request renewed approval.
10. Create approved RFAB-owned files and manifest.
11. Run only selected validation commands that the user authorized.
12. Report success, warnings, and recovery instructions.

A scaffold failure may leave a partially created project. The generator must report the exact destination and partial state. It must not recursively delete the destination as an automatic cleanup action.

## 9. Process runner design

The process runner accepts a structured request, not a free-form command string.

Illustrative request fields:
- Executable path or resolved command entry point.
- Argument array, each argument a separate string.
- Working directory.
- Explicit environment-variable allowlist.
- Timeout and cancellation policy.
- Output capture policy.
- Whether network access is expected.
- Redaction rules for logs.

The runner must:
- Resolve the executable before launch and record its path/version.
- Use PowerShell/.NET process APIs with argument handling supported by the selected PowerShell 7 minimum version.
- Avoid `Invoke-Expression` and arbitrary command-string evaluation.
- Handle Windows `.cmd` wrappers through a narrow, documented and tested invocation boundary.
- Never interpolate untrusted project names or paths into a general shell command.
- Capture stdout, stderr, exit code, start/end time, and timeout/cancellation outcome.
- Treat any nonzero exit code as failure.
- Test paths containing spaces and permitted non-ASCII characters.
- Redact sensitive environment values and avoid logging tokens.
- Never execute a scaffold or validation command during `inspect` or `plan`.

Exact implementation APIs and wrapper strategy remain subject to a tested PowerShell 7 baseline.

## 10. File planning and safe writes

### 10.1 Plan model

Each planned file action should contain:
- Action ID.
- Artifact ID and artifact version.
- Destination relative path.
- Action type: create, unchanged, conflict, drift, missing-managed-file, or blocked.
- Expected content hash.
- Existing content hash, when safe and useful.
- Manifest action.
- Explanation and required user decision.

Plans should be deterministic for the same project snapshot, adapter version, artifact selection, and generator version.

### 10.2 Path safety

- Canonicalize the project root and each target path.
- Reject absolute artifact paths and parent traversal.
- Verify resolved destinations remain under the project root.
- Detect symlinks/reparse points in path segments and refuse unsafe redirection.
- Re-check immediately before each write.
- Do not trust adapter-provided paths without universal validation.
- Do not follow a manifest path outside the project root.

### 10.3 Write behavior

The initial writer supports create-only behavior for new RFAB-owned paths. If a target exists:
- If content is identical, report unchanged.
- If it is a managed file with a matching recorded hash, report unchanged.
- If it differs from the recorded hash, report drift and preserve it.
- If it is not listed in the manifest, report an unmanaged collision and preserve it.

No force-overwrite or automatic merge is provided.

### 10.4 Failure handling

Before writing, validate the entire plan and manifest. Write each new file using a safe temporary-file-and-rename pattern where supported. Record completed actions. If a later write fails, do not delete or overwrite user files to simulate rollback. Report exactly which RFAB files were created and which actions remain incomplete. A later repair run may complete missing files after a fresh preview and approval.

## 11. Manifest schema proposal

The exact JSON Schema and migration policy are still open. The following is a conceptual example only:

```json
{
  "schemaVersion": "1.0",
  "generator": {
    "name": "RFAB",
    "version": "1.0.0"
  },
  "project": {
    "adapterId": "react-vite-spa",
    "adapterVersion": "1.0.0",
    "framework": "React",
    "applicationType": "client-spa"
  },
  "artifacts": [
    {
      "id": "r fab.project-profile",
      "version": "1.0.0",
      "path": "docs/rfab/PROJECT_PROFILE.md",
      "sha256": "<64-character-lowercase-hex>",
      "generatorVersion": "1.0.0"
    }
  ]
}
```

The artifact ID above is illustrative and must be replaced by a valid stable identifier before implementation. The implementation must define:
- Canonical path separators and case-sensitivity behavior.
- Duplicate ID and duplicate path handling.
- JSON schema validation and unsupported schema behavior.
- Hash encoding and newline/byte rules.
- Manifest self-integrity and concurrent-edit handling.
- Schema migration and downgrade behavior.

A malformed or unsupported manifest blocks managed writes. The generator must preserve it and request manual review.

## 12. Approval and plan integrity

Approval applies to one displayed plan snapshot, not to future or changed plans.

The approval record should identify:
- Operation mode.
- Canonical project/destination root.
- Adapter and adapter version.
- Selected artifact IDs and versions.
- Scaffold executable/arguments where applicable.
- File actions and destination paths.
- Dependency-installation/network implications.
- Plan fingerprint or equivalent snapshot identifier.
- Time and approval outcome.

Immediately before execution, recompute relevant safety and conflict checks. If any material input or destination has changed, stop and require a refreshed preview and approval.

Non-interactive execution must require an explicit confirmation option tied to the plan; a generic `--yes` must not silently approve unknown or changed actions.

## 13. Logging, exit codes, and user reporting

The detailed exit-code mapping remains open, but categories must be stable and documented:
- Success.
- User cancellation.
- Invalid input.
- Unsupported/ambiguous project.
- Conflict or drift.
- Missing prerequisite.
- Scaffold/process failure.
- Validation failure.
- Timeout/cancellation.
- Internal error.

Every run should produce a concise human-readable summary and an optional structured log. Report planned, completed, skipped, and blocked actions separately. Logs must not contain credentials, secret environment values, or full project source files.

## 14. Testing strategy

Testing is layered:

### Unit tests
- Adapter marker evaluation and confidence.
- Compatibility range evaluation.
- Plan determinism.
- Path normalization and traversal rejection.
- Manifest parsing/schema/version behavior.
- Hash calculation and drift classification.
- Collision and idempotency rules.
- Approval fingerprint invalidation.
- Exit-code mapping and redaction.

### Integration tests
- Each adapter's detection against clean fixtures.
- Existing-project adoption with no framework-owned file changes.
- Existing RFAB manifest and repeat adoption.
- Collisions, drift, missing managed files, malformed manifest.
- Interrupted writes and repair preview.
- Process runner behavior with Windows command wrappers.
- Paths with spaces and non-ASCII characters.
- Dry-run filesystem non-mutation.
- Scaffold success/failure and partial destination recovery.

### Acceptance evidence
For each supported adapter, record:
- Exact framework, CLI, Node.js, TypeScript, PowerShell, and package-manager versions.
- OS version and scaffold options.
- Clean creation results.
- Existing-project detection/adoption results.
- Before/after file inventory and diff proving protected files unchanged.
- Type-check/test/build outcomes where applicable.
- Repeat-run and drift results.
- Failure/recovery results.

A test fixture is not a substitute for a real scaffold test. No adapter is supported until the declared matrix has passing evidence.

## 15. Open design decisions

The following remain open and must be resolved before implementation:
1. Minimum supported PowerShell 7 version.
2. Exact supported framework/CLI/runtime version ranges.
3. Exact non-interactive scaffold invocation strategy for each adapter.
4. Package-manager defaults for new projects.
5. Final CLI command and option design.
6. Final manifest JSON Schema, path rules, and migration policy.
7. Exact exit-code values and structured log format.
8. Whether monorepo subproject targeting is excluded from the first release (recommended: exclude).
9. Whether a user may select individual RFAB artifacts or only named artifact sets.
10. Distribution and update mechanism for generator and adapter packages.

## 16. Recommended implementation sequence (not authorization)

When implementation is separately approved, proceed in this order:

1. Finalize universal requirements and adapter specifications.
2. Select and document minimum PowerShell 7 version.
3. Finalize manifest schema and stable artifact catalog.
4. Implement and unit-test path safety, manifest validation, planning, and hash/drift logic.
5. Implement read-only detection and compatibility assessment for one adapter.
6. Implement preview/approval and create-only file writing.
7. Add existing-project adoption for the first adapter and prove protected files remain unchanged.
8. Implement the process runner and new-project scaffold for that adapter.
9. Validate end-to-end, including failure and recovery cases.
10. Add Vue and Angular only after their adapters pass the same readiness gates.
11. Publish compatibility evidence and request explicit release approval.

This sequence intentionally establishes non-destructive behavior before adding scaffold execution.

## 17. Change history

| Version | Date | Change | Status |
|---|---|---|---|
| 0.1 | 2026-12-02 | Initial implementation design covering architecture, adapters, adoption, scaffolding, manifests, safety, and validation | Design draft; not approved; no implementation authorization |
