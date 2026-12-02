# RFAB Generator Technical Design Review

**Status:** Technical recommendation — proposed, not approved  
**Version:** 0.1  
**Date:** 2026-12-01  
**Scope:** Documentation-only evaluation of implementation options for the future RFAB generator  
**Related documents:** Generator Requirements Specification v0.1; React, Vue, and Angular Adapter Specifications v0.2; Cross-Adapter Architecture Review v0.1  
**Implementation status:** No generator code was modified or executed. No framework project was scaffolded. No packages were installed. This review does not authorize implementation.

## 1. Executive summary

The generator requirements are sufficiently developed to compare implementation approaches, but they are not yet a complete implementation contract. Three design areas need a deliberate decision:

1. The implementation language and supported runtime.
2. A safe, repeatable way to invoke framework-native scaffolding tools on Windows.
3. A manifest and conflict policy for RFAB-owned files.

### Recommended direction

For an initial Windows-first release, retain **PowerShell as the generator implementation language, but target PowerShell 7 explicitly** rather than treating Windows PowerShell 5.1 as an interchangeable runtime. Keep the generator modular so the universal policy and adapter contracts are not coupled to PowerShell-specific behavior.

Use framework-native scaffolding tools through a dedicated process-invocation layer. Each adapter must own its exact, version-bounded scaffold command and arguments. The generator must capture the process result and must not build commands by concatenating untrusted names or paths into shell strings.

Store RFAB ownership metadata in a versioned JSON manifest under a dedicated .rfab/ directory in the generated project. Track each managed artifact by stable ID, version, relative path, and SHA-256 content hash. A hash mismatch is drift, not permission to overwrite: preserve the file and report a conflict.

These are recommendations for review. They do not become accepted architecture decisions until the user explicitly approves them.

## 2. Decision boundaries

This review evaluates implementation choices against the current generator requirements. It does not decide:
- Which adapter versions are supported.
- Whether all three framework adapters are ready for release.
- Whether existing-project adoption belongs in the first release.
- Which optional framework capabilities should be offered.
- Whether framework-owned files may ever be patched.
- Whether the existing PowerShell starter-kit is safe or correct.

Those matters remain open in the requirements and adapter specifications.

## 3. Implementation language options

### Option A — PowerShell 7

**Advantages**
- Native fit for the initial Windows-first environment and for the existing PowerShell starter-kit.
- No need to introduce a second implementation language solely to replace the current script.
- Supports structured functions, filesystem operations, JSON, process control, and useful automation/reporting.
- PowerShell 7 runs on Windows, macOS, and Linux, so the design is not inherently Windows-only.
- Can be installed alongside Windows PowerShell 5.1.

**Risks and constraints**
- PowerShell 7 must be an explicit prerequisite; compatibility with 5.1 must not be assumed.
- Native executable invocation, argument passing, stderr, and exit-code behavior need deliberate handling.
- PowerShell error records and native process exit codes are separate mechanisms. The implementation must check both.
- PowerShell-specific code can become difficult to maintain if universal generator policy, adapter metadata, and filesystem operations are mixed together.
- Script execution policy and installation guidance need clear documentation; the generator must not ask users to weaken system-wide security settings as a routine prerequisite.

**Assessment:** Best fit for a first Windows-oriented release, provided PowerShell 7 is pinned as the supported runtime and tested explicitly.

### Option B — Node.js / TypeScript

**Advantages**
- Aligns with the JavaScript/TypeScript ecosystem used by the target frontend frameworks.
- Provides a natural path to a cross-platform CLI and shared types for adapter definitions and manifest schemas.
- Could make future integration with npm-based tooling and developer workflows convenient.
- TypeScript can provide stronger compile-time contracts for generator inputs and adapter metadata.

**Risks and constraints**
- Adds Node.js and package/runtime distribution decisions to a tool intended to help users create Node-based projects.
- Windows process invocation still requires care: npm and many package-manager entry points are .cmd wrappers, and Node's process APIs have platform-specific behavior around them.
- A TypeScript CLI introduces a build/distribution lifecycle, dependency supply-chain concerns, and additional packaging decisions.
- Rewriting the existing PowerShell starter-kit in TypeScript before validating requirements would add scope without proving that it solves the current safety gaps.

**Assessment:** A credible future option if RFAB becomes a broadly distributed cross-platform developer CLI. It is not clearly justified as the first implementation step.

### Option C — Python

**Advantages**
- Readable scripting language with mature filesystem, hashing, JSON, and process APIs.
- Cross-platform and suitable for automation.
- Could be approachable for general-purpose scripting.

**Risks and constraints**
- Adds a Python runtime and packaging/distribution choice.
- Less directly aligned with the frontend project ecosystem than Node.js.
- Does not remove the need to handle Windows command wrappers and process exit behavior.
- Would require a new implementation rather than building on the existing starter-kit.

**Assessment:** Technically viable, but no compelling advantage over PowerShell 7 for this Windows-first initial scope.

### Recommendation

**Recommend Option A: PowerShell 7 for the initial generator**, with the following boundaries:

- Declare PowerShell 7 as the supported runtime; do not silently fall back to Windows PowerShell 5.1.
- Use a documented minimum supported PowerShell 7 release selected during implementation planning and verified in CI.
- Keep adapter definitions declarative where practical (for example, JSON data plus adapter-specific validation logic).
- Separate universal policy, adapter behavior, process execution, file planning, manifest handling, and reporting into testable modules/functions.
- Avoid using PowerShell-specific behavior as part of the universal architecture standard.
- Reconsider Node.js/TypeScript if cross-platform distribution, richer CLI UX, or ecosystem integration becomes a primary product requirement.

## 4. Framework scaffold invocation on Windows

The generator should not attempt to reproduce the internal behavior of React, Vue, or Angular scaffolding. Each adapter should invoke its framework's supported native tool and then validate the resulting project.

### Proposed invocation contract

Each adapter must declare:
- A stable adapter ID and adapter-specification version.
- The scaffold tool and supported version range.
- The executable or command entry point.
- An argument list, with each argument kept separate.
- The working directory.
- Required environment variables, if any.
- Whether the scaffold tool may access the network.
- Whether dependency installation occurs as part of scaffolding.
- Expected output paths and framework-native markers.
- Expected process exit behavior.
- Post-scaffold validation commands.

The universal runner should:
1. Resolve and validate the destination path.
2. Check prerequisites and report the versions found.
3. Confirm the destination does not already contain user data that would be overwritten.
4. Show the planned command, arguments, working directory, network/package-install implications, and output location.
5. Require explicit confirmation before execution.
6. Invoke the process through one tested process-runner abstraction.
7. Capture stdout, stderr, process exit code, elapsed time, and tool version.
8. Treat a nonzero exit code as failure even if output looks successful.
9. Validate the generated native project structure before reporting success.
10. Report partial output and safe recovery steps if the scaffold fails; do not automatically delete the destination.

### Windows-specific concern

A command such as npm create may resolve through a Windows command wrapper rather than a directly executable binary. The implementation must not assume that a command which works when typed interactively can be launched identically through every process API.

The process-runner design must be tested with the actual Windows command wrappers used by the selected Node.js/package-manager versions. It should use structured executable/argument handling wherever supported. If a wrapper requires cmd.exe, that boundary must be explicit, narrowly scoped, and tested; arbitrary user-provided strings must never be interpolated into a shell command.

### Adapter-specific implications

| Adapter | Candidate scaffold | Design requirement |
|---|---|---|
| React | Vite React + TypeScript scaffold | Keep the declared target constrained to the React SPA profile; verify the exact Vite command/options and output layout for the supported version. |
| Vue | create-vue | Treat create-vue prompts/options as adapter-owned configuration; verify non-interactive behavior and the exact resulting options. |
| Angular | Angular CLI | Prefer Angular CLI workspace generation; verify invocation and options against the declared CLI version and preserve Angular-native structure. |

The commands in the adapter drafts are candidates, not yet validated invocation contracts. No exact command should be promoted to supported status until tested on the declared Windows environment and any other advertised operating systems.

### Recommendation

Use a shared process-runner contract, but let each adapter define the exact scaffold executable and argument vector. Do not create one universal shell command template for all frameworks.

## 5. RFAB-owned file manifest

### Recommended location

Use a dedicated directory:

    <project-root>/
      .rfab/
        manifest.json

The manifest is RFAB metadata, not a replacement for the framework's package manifest or configuration. The generator should create it only after the user has approved adding RFAB-managed artifacts.

### Candidate manifest shape

    {
      "schemaVersion": 1,
      "generator": {
        "id": "rfab",
        "version": "0.1.0"
      },
      "adapter": {
        "id": "react-vite",
        "specificationVersion": "0.2"
      },
      "managedArtifacts": [
        {
          "artifactId": "rfab.project-profile",
          "artifactVersion": "1.0.0",
          "path": "docs/rfab/PROJECT_PROFILE.md",
          "sha256": "<hash-of-generated-file>",
          "createdByGeneratorVersion": "0.1.0"
        }
      ]
    }

This is an illustrative schema, not a finalized API. The final schema should define required fields, path normalization, case-sensitivity behavior, duplicate IDs, unknown schema versions, and forward/backward compatibility.

### Required behavior

| Current state | Required generator behavior |
|---|---|
| Manifest and managed file both absent | Offer to create the selected artifact and record it. |
| Manifest exists; file hash matches | Treat as unchanged; no-op. |
| Manifest exists; file differs from recorded hash | Preserve file; report user modification/drift; do not overwrite. |
| Manifest lists a file that is missing | Report missing artifact; offer recreation only after explicit confirmation. |
| Target path exists but is not listed in the manifest | Treat as an unmanaged collision; preserve and report. |
| Manifest is malformed or uses an unsupported schema version | Stop managed-file updates; preserve all files and report the issue. |
| Manifest entry points outside the project root | Reject the entry and stop the affected operation. |
| Manifest itself has been modified unexpectedly | Preserve it; stop automated reconciliation and request review. |

### Important ownership rule

A manifest entry records that RFAB originally created or manages an artifact. It does not give RFAB perpetual authority to replace that file.

The content hash is a change detector, not an overwrite permission. If a user edits an RFAB-created file, the generator must recognize the difference and preserve the user's version.

### Future update model

A later update feature may offer a three-way comparison:
- Previously generated RFAB version.
- Current user file.
- Proposed new RFAB version.

It should present a diff and require explicit user action. Automatic merging or overwriting should not be part of the first release.

## 6. Safety and reliability requirements to add

The existing Generator Requirements Specification already contains strong preservation principles. The following implementation-level requirements should be added or made more explicit:

1. **Runtime declaration:** supported PowerShell runtime and version range are explicit.
2. **Process abstraction:** all scaffold and validation processes pass through a single tested runner.
3. **Argument safety:** executable and arguments are represented separately; shell use is exceptional and documented.
4. **Process result:** capture stdout, stderr, exit code, timeout/cancellation status, and tool version.
5. **Destination safety:** resolve the real destination and validate every write remains within the approved project root.
6. **Manifest schema:** version the manifest and validate it before making managed-file changes.
7. **Drift protection:** changed RFAB-owned files are preserved by default.
8. **Recovery:** record each completed operation so an interrupted run can explain partial state without destructive cleanup.
9. **No hidden installs:** network access and dependency installation are visible and require authorization.
10. **Test evidence:** validate process invocation, manifest drift handling, path safety, and dry-run non-mutation on Windows.

## 7. Proposed test scenarios

These are acceptance-test candidates, not completed tests.

### Process runner
- PowerShell 7 supported version is present.
- PowerShell 7 is missing or unsupported.
- Node/npm is missing.
- npm wrapper invocation works from a path containing spaces.
- Project name contains allowed non-ASCII characters.
- Scaffold returns a nonzero exit code.
- Scaffold emits warnings to stderr but succeeds.
- Scaffold hangs or is cancelled.
- Scaffold creates partial output and then fails.
- Network access is unavailable.
- Package installation is declined.

### Manifest
- New manifest creation.
- Existing valid manifest read.
- Unknown schema version.
- Invalid JSON.
- Duplicate artifact IDs.
- Duplicate paths.
- Hash match and no-op.
- User-edited managed file.
- Deleted managed file.
- Unmanaged file collision.
- Path traversal attempt.
- Symlink/reparse-point escape.
- Manifest modified by user.
- Repeat execution produces no duplicate files or content.

### Dry-run and recovery
- Dry-run performs no writes, installs, or scaffold execution.
- User cancellation performs no writes.
- Failure after some approved file creations reports exactly what happened.
- Retry after partial failure does not overwrite user content.
- A report contains enough information for a beginner to understand what was created and what needs attention.

## 8. Proposed decision register

| ID | Decision | Recommendation | Status |
|---|---|---|---|
| GTD-01 | Initial implementation language | PowerShell 7 | Proposed; user approval required |
| GTD-02 | Windows PowerShell 5.1 support | Do not support as an interchangeable runtime for v0.1 | Proposed; user approval required |
| GTD-03 | Scaffold execution | Adapter-defined executable and argument vector through a shared tested process runner | Proposed; user approval required |
| GTD-04 | RFAB manifest location | .rfab/manifest.json | Proposed; user approval required |
| GTD-05 | Manifest integrity | Versioned JSON schema with SHA-256 per managed artifact | Proposed; user approval required |
| GTD-06 | Modified managed files | Preserve and report drift; never silently overwrite | Proposed; user approval required |
| GTD-07 | Framework-owned files | No modification in the initial release | Consistent with current requirements; reaffirmation requested |
| GTD-08 | First release scope | New-project scaffolding first; decide separately whether existing-project adoption is deferred | Open |

## 9. Recommended next sequence

1. Review and approve, revise, or reject the proposed decisions in Section 8.
2. Update the Generator Requirements Specification to incorporate only approved decisions.
3. Create a generator implementation design with module boundaries, data contracts, process-runner behavior, manifest schema, and exit-code map.
4. Define adapter compatibility matrices and exact scaffold invocations.
5. Review the existing PowerShell starter-kit against the approved design.
6. Only after explicit implementation authorization, modify the generator.
7. Validate it on Windows using a disposable test directory and the full safety test suite.

**No implementation should begin merely because this review is accepted.** The implementation authorization must be a separate explicit decision.

## 10. References

- [PowerShell overview — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/scripting/overview)
- [PowerShell 7 migration and side-by-side installation — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/scripting/whats-new/migrating-from-windows-powershell-51-to-powershell-7)
- [PowerShell error handling and native process exit codes — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_error_handling)
- [PowerShell support lifecycle — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/scripting/install/powershell-support-lifecycle)
- [Node.js child process documentation](https://nodejs.org/api/child_process.html)

## 11. Change history

| Version | Date | Change | Status |
|---|---|---|---|
| 0.1 | 2026-12-01 | Initial technical design review and recommendations | Proposed; not approved |
