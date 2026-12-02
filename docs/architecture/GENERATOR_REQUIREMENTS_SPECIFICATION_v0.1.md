# RFAB Generator Requirements Specification

**Status:** Draft for review — not approved and not implementation authorization  
**Version:** 0.1  
**Scope:** Universal requirements for the future RFAB project generator  
**Related work:** Reconstructed Architecture Standard v1.0-R; adapter specifications v0.2  
**Important:** This document defines candidate requirements. It does not authorize modifying or executing the existing PowerShell starter-kit generator.

## 1. Purpose
Define a safe, framework-adaptive generator that creates a new frontend project through the selected framework's official scaffold and/or adds RFAB documentation and conventions to an existing compatible project.

The generator is an implementation tool, not the authority for RFAB architecture. Its behavior must trace to an approved standard, an approved adapter specification, and explicit user selections.

## 2. Scope and exclusions

### In scope
- New-project creation using supported framework scaffolds.
- Detection and classification of an existing supported project.
- Optional addition of RFAB-owned documentation and architecture artifacts.
- Preview/dry-run, collision detection, safe file creation, logs, and repeat-run behavior.
- Framework-specific adapter invocation and validation.
- Windows/PowerShell support as an intended initial environment, subject to testing.

### Out of scope until separately specified
- Automatic application feature implementation.
- Automatic selection or installation of optional routing, state, UI, data, or form libraries.
- Rewriting framework-owned configuration or source files.
- Publishing, deployment, cloud provisioning, or account creation.
- Migration of arbitrary legacy applications.
- Claiming universal framework compatibility.
- Modifying the existing starter-kit generator before review and approval.

## 3. Design principles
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

## 4. Supported targets and readiness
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

## 5. User inputs and workflow
The exact user interface is an open design choice. At minimum, the generator must obtain or validate:
- Operation: create new project or add RFAB to existing project.
- Target adapter.
- Project name and destination for new projects.
- Existing project path for adoption.
- Package manager choice or detected package manager.
- Optional framework capabilities (router, state, styling, testing, E2E, SSR where applicable).
- RFAB artifact set to add.
- Whether dependency installation is authorized.
- Whether any supported patch operation is authorized.

Defaults must be visible before execution. The generator must not infer consent to install optional dependencies or overwrite files.

## 6. Project detection
For existing projects, detection must be evidence-based and report confidence:
- React/Vite: inspect package manifest and Vite/React dependencies/configuration.
- Vue: inspect package manifest, Vue/Vite dependencies, and Vue project files.
- Angular: inspect `angular.json`, package manifest, and Angular CLI workspace structure.

If detection is ambiguous, multiple frameworks coexist, or files conflict, stop and request user direction. Do not guess and write.

Detection must not execute project scripts or install packages.

## 7. Scaffold invocation
- Use the framework's documented scaffold tool and version-compatible options.
- Validate command availability and prerequisites before running.
- Prefer reproducible invocation over hidden global machine state.
- Capture command, arguments, tool versions, output, exit code, and scaffold options.
- Do not pass untrusted project names or paths into shell commands without safe argument handling.
- Do not delete an existing destination.
- Do not run package installation unless the user authorized it.
- If scaffold fails, report whether destination was created and what cleanup is safe; never automatically delete user data.

## 8. File operation and collision policy
The following is the proposed default policy:

| Situation | Required behavior |
|---|---|
| New RFAB file path does not exist | May create after preview/approval |
| Existing file is byte-identical to intended RFAB content | Report unchanged |
| Existing RFAB-managed file differs from expected content | Preserve; report conflict |
| Existing non-RFAB file occupies target path | Preserve; report conflict |
| Framework-owned file would need modification | Refuse unless a specific approved patch operation exists |
| File is outside approved project root | Refuse |
| Symbolic link / reparse point redirects outside project | Detect and refuse or require safe handling |
| Partial operation failure | Report completed actions; preserve originals; provide recovery details |

No force-overwrite mode is permitted as a default. Any future patch operation must define exact file scope, backup/diff behavior, rollback, and tests.

## 9. Dry-run, approval, and execution
Dry-run must:
- Perform detection and read-only inspection.
- Show intended file creations and any proposed modifications.
- Show scaffold command and optional dependency actions.
- Show conflicts and blocked actions.
- Make no filesystem changes and run no package installation.

Execution must require explicit confirmation after the preview for any operation that creates a project, writes files, modifies files, or installs dependencies. A user-selected non-interactive mode must require an explicit confirmation flag or equivalent deliberate authorization.

## 10. Idempotence and repeat runs
The generator must maintain a manifest of RFAB-owned artifacts, including artifact ID, version, path, and content hash or equivalent integrity metadata.

On repeat execution:
- Identical managed file: no-op.
- User-modified managed file: preserve and report drift.
- Missing managed file: report; recreate only after explicit selection.
- Unknown file at managed path: preserve and report conflict.
- No duplicate blocks or repeated insertions.
- No automatic rollback of user modifications.

## 11. Dependency and package-manager policy
- Detect and preserve an existing package manager and lockfile.
- For a new project, make package manager choice explicit or use a documented default approved for that adapter.
- Never mix lockfiles.
- Do not add optional runtime or development dependencies without explicit selection.
- Record package names, requested versions/ranges, rationale, and whether installation occurred.
- Do not silently upgrade existing packages.
- Dependency installation is a separate action from file generation unless explicitly authorized.

## 12. Security and privacy
- Treat paths, names, scaffold output, project files, and dependency metadata as untrusted input.
- Restrict writes to the resolved project root and validate path traversal.
- Avoid unsafe shell interpolation.
- Never collect or transmit project source, credentials, or telemetry by default.
- Do not write secrets to generated browser configuration.
- Do not treat client-side authorization as a security boundary.
- Log useful operational information without logging secret values.
- Avoid executing arbitrary project scripts during detection or dry-run.

## 13. Logging, exit codes, and recovery
The implementation specification must define stable exit codes for success, user cancellation, invalid input, unsupported project, conflict, prerequisite failure, scaffold failure, validation failure, and internal error.

Logs must include:
- Generator and adapter version.
- Selected target and options.
- Project path (appropriately normalized).
- Planned/completed actions.
- Commands and tool versions.
- Conflicts, warnings, and validation outcomes.
- Recovery instructions.

Do not include secret values or unnecessary file contents in logs.

## 14. Validation and test requirements
The generator must be tested against:
- Fresh empty destination.
- Destination already containing files.
- Existing supported project for each adapter.
- Ambiguous or unsupported project.
- Missing prerequisites.
- Offline or network failure during scaffold.
- Package installation failure.
- Existing file collisions.
- User-modified RFAB-managed file.
- Repeated identical run.
- Interrupted operation.
- Path traversal and symlink/reparse-point cases.
- Windows paths with spaces and non-ASCII characters.
- PowerShell execution policy / process invocation constraints.
- Dry-run filesystem non-mutation.

Adapter acceptance checks must separately validate scaffold, dev server, type-check/test/build commands and actual native layout.

## 15. Proposed architecture boundaries
The implementation should separate:
- CLI / user interaction layer.
- Universal orchestration and policy layer.
- Adapter registry and adapter-specific scaffold logic.
- Read-only project detection.
- File planning and conflict analysis.
- Safe file writer / manifest.
- Validation runner.
- Logging and recovery reporting.

These are logical responsibilities, not a mandated folder structure or programming language. Implementation architecture remains open until a technical design is approved.

## 16. Release readiness
A generator release candidate must include:
- Approved universal requirements and adapter specs.
- Tested compatibility manifests.
- Test results for every supported adapter.
- Security review of filesystem and process execution.
- Windows / PowerShell validation if advertised.
- User-facing documentation and recovery instructions.
- Versioning and migration policy.
- Explicit release approval.

## 17. Open decisions
- CLI language and distribution format.
- Interactive vs command-line parameter interface.
- Package manager defaults for new projects.
- Exact scaffold invocation strategy per adapter.
- RFAB-owned file manifest format and storage location.
- Whether to support safe, narrowly scoped patch operations.
- Exact exit code map and logging format.
- Whether existing project adoption is part of the first release or a later milestone.
- Which OS/shell combinations are supported in the first release.

## 18. Change history
| Version | Date | Change | Status |
|---|---|---|---|
| 0.1 | 2026-12-01 | Initial universal generator requirements draft | Not approved; no implementation authorization |
