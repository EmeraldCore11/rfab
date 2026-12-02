# RFAB Generator Requirements Specification

**Status:** Draft v0.2 — initial technical direction and first-release scope accepted; detailed requirements remain under review  
**Version:** 0.2  
**Date:** 2026-12-02  
**Scope:** Universal requirements for the future RFAB project generator  
**Related work:** Reconstructed Architecture Standard v1.0-R; React, Vue, and Angular Adapter Specifications v0.2; Generator Technical Design Review v0.1; ADR-GEN-001  
**Important:** This document does not authorize modifying, executing, or releasing the existing PowerShell starter-kit generator.

## 1. Purpose

Define a safe, framework-adaptive generator that creates a new frontend project through the selected framework's official scaffold and/or adds RFAB documentation and conventions to an existing compatible project.

The generator is an implementation tool, not the authority for RFAB architecture. Its behavior must trace to an approved standard, an approved adapter specification, and explicit user selections.

## 2. Scope and exclusions

### Candidate capabilities
- New-project creation using supported framework scaffolds.
- Detection and classification of an existing supported project.
- Optional addition of RFAB-owned documentation and architecture artifacts.
- Preview/dry-run, collision detection, safe file creation, logs, and repeat-run behavior.
- Framework-specific adapter invocation and validation.
- Initial Windows-first support using PowerShell 7, subject to declared version bounds and testing.

### Out of scope until separately specified
- Automatic application feature implementation.
- Automatic selection or installation of optional routing, state, UI, data, or form libraries.
- Rewriting framework-owned configuration or source files.
- Publishing, deployment, cloud provisioning, or account creation.
- Migration of arbitrary legacy applications.
- Claiming universal framework compatibility.
- Modifying the existing starter-kit generator before implementation review and separate authorization.

First-release scope decision: existing-project adoption is included alongside new-project creation. Adoption must begin with read-only assessment and preview, followed by explicit user approval before any writes.

## 3. Accepted technical direction

The following direction was accepted by the project owner and recorded in ADR-GEN-001. It guides subsequent detailed design.

1. **Initial implementation runtime:** PowerShell 7. Windows PowerShell 5.1 is not an interchangeable supported runtime for the initial generator.
2. **Framework scaffolding:** Use framework-native scaffolds. A shared process-runner abstraction executes adapter-defined executables and argument lists, captures process results, and validates output.
3. **Manifest location:** Store RFAB-managed artifact metadata in .rfab/manifest.json at the project root.
4. **Manifest format:** Use a versioned JSON schema. Each managed artifact records a stable ID, artifact version, relative path, and SHA-256 content hash.
5. **Drift protection:** A content-hash mismatch means the file has changed. Preserve it and report drift; do not silently overwrite.
6. **Framework-owned files:** The initial design does not modify framework-owned files. Any later patch capability requires separate narrow design and approval.

Acceptance of this direction is not approval of every detailed requirement in this draft and does not authorize implementation.

## 4. Design principles

1. Framework-adaptive, not directory-uniform.
2. Official scaffolds and native framework tooling are preferred.
3. Existing user content is preserved by default.
4. Optional capabilities require explicit selection.
5. Generator output is traceable and explainable.
6. Repeat execution is safe and idempotent.
7. Failure must not silently leave destructive partial changes.
8. Compatibility claims require recorded test evidence.
9. The generator does not silently change framework or dependency versions.
10. User approval of documentation is not automatically implementation authorization.
11. The manifest records provenance and integrity; it does not grant overwrite authority.
12. Framework-owned files remain outside the generator's write scope in the initial design.

## 5. Candidate targets and readiness

Initial candidate targets:
- React + TypeScript + Vite client-rendered SPA.
- Vue + TypeScript + create-vue + Vite SPA.
- Angular CLI + TypeScript application.

These are candidate targets only. An adapter is not marked supported until its readiness checklist has passed on the declared environment and its compatibility manifest is published.

A target registry must include:
- Adapter identifier and version.
- Framework and application type.
- Scaffold tool and exact invocation strategy.
- Supported runtime / CLI / language ranges.
- Package manager support.
- Supported OS and shell.
- Optional capability selections.
- Validation commands and evidence.
- Known limitations and exclusions.

The exact versions and support matrix remain open and must be evidenced through testing.

## 6. Runtime and implementation boundaries

### 6.1 Initial runtime direction
- The initial implementation target is PowerShell 7.
- The minimum supported PowerShell 7 version must be selected and documented before implementation.
- Runtime detection must fail clearly when the installed version is unsupported.
- The generator must not silently fall back to Windows PowerShell 5.1.
- Support for macOS or Linux must not be claimed until separately tested.

### 6.2 Logical responsibilities
The implementation should separate:
- CLI / user interaction.
- Universal orchestration and policy.
- Adapter registry and adapter-specific scaffold logic.
- Read-only project detection.
- Process execution.
- File planning and conflict analysis.
- Manifest validation and management.
- Safe file writing.
- Validation runner.
- Logging and recovery reporting.

These are logical responsibilities, not a mandated folder structure.

## 7. User inputs and workflow

The exact user interface is an open design choice. At minimum, the generator must obtain or validate:
- Operation: create a new project or add RFAB to an existing supported project.
- Target adapter.
- Project name and destination for new projects.
- Existing project path for adoption.
- Package manager choice or detected package manager.
- Optional framework capabilities (router, state, styling, testing, E2E, SSR where applicable).
- RFAB artifact set to add.
- Whether dependency installation is authorized.
- Whether any future supported patch operation is authorized.

Defaults must be visible before execution. The generator must not infer consent to install optional dependencies or overwrite files.

## 8. Project detection

For existing projects, detection must be evidence-based and report confidence:
- React/Vite: inspect package manifest and Vite/React dependencies/configuration.
- Vue: inspect package manifest, Vue/Vite dependencies, and Vue project files.
- Angular: inspect angular.json, package manifest, and Angular CLI workspace structure.

If detection is ambiguous, multiple frameworks coexist, or files conflict, stop and request user direction. Do not guess and write.

Detection must not execute project scripts or install packages.

## 9. Scaffold invocation and process runner

Each adapter must declare:
- Stable adapter ID and adapter-specification version.
- Scaffold tool and supported version range.
- Executable or command entry point.
- Argument list, with each argument kept separate.
- Working directory.
- Required environment variables, if any.
- Network access implications.
- Whether dependency installation occurs as part of scaffolding.
- Expected output paths and framework-native markers.
- Post-scaffold validation commands.

The shared process runner must:
1. Validate executable availability and prerequisites.
2. Use structured executable/argument handling wherever supported.
3. Avoid concatenating untrusted names or paths into shell command strings.
4. Make any required shell-wrapper boundary explicit, narrow, and tested.
5. Capture stdout, stderr, process exit code, elapsed time, and tool version.
6. Distinguish process exit codes from PowerShell error records.
7. Support defined timeout and cancellation behavior.
8. Treat a nonzero exit code as failure even if output appears successful.
9. Preserve partial output and report safe recovery steps after failure.

### Windows-specific requirements
Some Node.js package-manager commands resolve through Windows command wrappers such as .cmd files. The implementation must not assume that interactive-shell behavior is identical to process API behavior.

The process runner must be tested with the actual wrappers and tool versions used by each supported adapter, including paths with spaces and permitted non-ASCII characters. If cmd.exe is required, that boundary must be explicit and safely constructed. User-provided input must not be interpolated into arbitrary shell commands.

### Adapter-specific candidate scaffolds
- React: Vite React + TypeScript scaffold, within the constrained SPA target.
- Vue: create-vue, with adapter-owned configuration of prompts and options.
- Angular: Angular CLI, preserving native workspace conventions.

Commands in adapter drafts are candidates until exact options and versions have been tested.

## 10. File operation and collision policy

The initial write policy is:

| Situation | Required behavior |
|---|---|
| New RFAB file path does not exist | May create after preview and explicit approval |
| Existing file is byte-identical to intended RFAB content | Report unchanged |
| Existing RFAB-managed file differs from recorded content hash | Preserve; report drift/conflict |
| Existing non-RFAB file occupies target path | Preserve; report conflict |
| Framework-owned file would need modification | Refuse in the initial design |
| File is outside approved project root | Refuse |
| Symbolic link / reparse point redirects outside project | Detect and refuse |
| Partial operation failure | Report completed actions; preserve originals; provide recovery details |

No force-overwrite mode is permitted as a default. The initial design does not permit patching framework-owned files. Any later patch operation requires a separate design, explicit approval, diff/backup behavior, rollback plan, and tests.

## 11. Dry-run, approval, and execution

Dry-run must:
- Perform detection and read-only inspection.
- Show intended file creations and any proposed modifications.
- Show scaffold executable, arguments, working directory, and package/network implications.
- Show conflicts and blocked actions.
- Make no filesystem changes.
- Execute no scaffold process and run no package installation.

Execution must require explicit confirmation after the preview for any operation that creates a project, writes files, modifies files, or installs dependencies. A user-selected non-interactive mode must require an explicit confirmation flag or equivalent deliberate authorization.

## 12. RFAB-owned artifact manifest

### 12.1 Location and format
The manifest is stored at .rfab/manifest.json in the project root. It is RFAB metadata, not a replacement for the framework package manifest or configuration.

The manifest uses a versioned JSON schema. The exact schema remains to be completed in the implementation design.

### 12.2 Required artifact metadata
Each managed artifact must record:
- Stable artifact ID.
- Artifact version.
- Project-relative path.
- SHA-256 hash of the generated file content.
- Generator version that created or last intentionally updated the artifact.

The manifest must also identify its schema version and the relevant generator and adapter metadata.

### 12.3 Required behavior

| Current state | Required behavior |
|---|---|
| Manifest and managed file both absent | Offer to create selected artifact and record it |
| Manifest exists; file hash matches | No-op |
| Manifest exists; file differs from recorded hash | Preserve file and report drift; do not overwrite |
| Manifest lists a file that is missing | Report missing artifact; recreate only after explicit confirmation |
| Target path exists but is not listed in manifest | Preserve and report unmanaged collision |
| Manifest malformed or schema unsupported | Stop managed-file updates; preserve files and report |
| Manifest path resolves outside project root | Reject and stop affected operation |
| Manifest itself has unexpected changes | Preserve it; stop automated reconciliation and request review |

### 12.4 Ownership rule
A manifest entry records provenance and expected content. It does not grant RFAB perpetual authority to replace a file. A hash mismatch is a change detector, not overwrite permission.

### 12.5 Future update model
A future update feature may offer a three-way comparison of:
- Previously generated RFAB version.
- Current user file.
- Proposed new RFAB version.

It must present differences and require explicit user action. Automatic merge or overwrite is not part of the initial design.

## 13. Dependency and package-manager policy

- Detect and preserve an existing package manager and lockfile.
- For a new project, make package manager choice explicit or use a documented adapter-approved default.
- Never mix lockfiles.
- Do not add optional runtime or development dependencies without explicit selection.
- Record package names, requested versions/ranges, rationale, and whether installation occurred.
- Do not silently upgrade existing packages.
- Dependency installation is a separate action from RFAB file generation unless explicitly authorized.
- Clearly disclose when a framework scaffold itself performs dependency installation.

## 14. Security and privacy

- Treat paths, names, scaffold output, project files, and dependency metadata as untrusted input.
- Restrict writes to the resolved project root and validate path traversal.
- Resolve and check symbolic links/reparse points to prevent writes outside the approved root.
- Avoid unsafe shell interpolation.
- Never collect or transmit project source, credentials, or telemetry by default.
- Do not write secrets to generated browser configuration.
- Do not treat client-side authorization as a security boundary.
- Log useful operational information without logging secret values.
- Avoid executing arbitrary project scripts during detection or dry-run.

## 15. Logging, exit codes, and recovery

The implementation design must define stable exit codes for:
- Success.
- User cancellation.
- Invalid input.
- Unsupported project or adapter.
- Conflict.
- Prerequisite failure.
- Scaffold failure.
- Validation failure.
- Timeout/cancellation.
- Internal error.

Logs must include:
- Generator and adapter version.
- Selected target and options.
- Project path (appropriately normalized).
- Planned and completed actions.
- Executable, arguments, and tool versions, with sensitive values redacted.
- Process exit code and validation outcomes.
- Conflicts, warnings, and recovery instructions.

Do not include secret values or unnecessary file contents in logs. Recovery reporting must describe partial state without automatically deleting user data.

## 16. Validation and test requirements

The generator must be tested against:
- Fresh empty destination.
- Destination already containing files.
- Existing supported project for each adapter, if adoption is included.
- Ambiguous or unsupported project.
- Missing or unsupported prerequisites.
- Offline or network failure during scaffold.
- Package installation failure or declined installation.
- Existing file collisions.
- User-modified RFAB-managed file.
- Repeated identical run.
- Interrupted operation.
- Process timeout and cancellation.
- Path traversal and symlink/reparse-point cases.
- Windows paths with spaces and non-ASCII characters.
- PowerShell runtime and native process invocation constraints.
- Dry-run filesystem non-mutation.
- Malformed and unsupported manifest versions.
- Manifest drift, missing files, and duplicate entries.

Adapter acceptance checks must separately validate scaffold, dev server, type-check/test/build commands, and actual native layout.

These are required test scenarios, not completed tests. No compatibility claim is valid until evidence is recorded.

## 17. Release readiness

A generator release candidate must include:
- Approved universal requirements and adapter specifications.
- Tested compatibility manifests.
- Test results for every supported adapter.
- Security review of filesystem and process execution.
- Windows / PowerShell validation if advertised.
- User-facing documentation and recovery instructions.
- Manifest schema and migration policy.
- Versioning policy.
- Explicit release approval.

## 18. Open decisions

The following remain unresolved:
- Exact minimum supported PowerShell 7 version.
- Exact scaffold invocation and supported version ranges for each adapter.
- Package manager defaults for new projects.
- Interactive vs command-line parameter interface.
- Final manifest schema details, including path normalization and schema evolution.
- Exact exit code map and logging format.
- Whether additional operating systems/shells are supported in the first release.
- Detailed module layout and distribution format.

## 19. Change history

| Version | Date | Change | Status |
|---|---|---|---|
| 0.1 | 2026-12-01 | Initial universal generator requirements draft | Historical draft; retained |
| 0.2 | 2026-12-02 | Incorporated accepted technical direction from ADR-GEN-001; expanded process-runner, manifest, drift, and safety requirements; first-release adoption scope subsequently accepted | Draft; remaining details open; no implementation authorization |
