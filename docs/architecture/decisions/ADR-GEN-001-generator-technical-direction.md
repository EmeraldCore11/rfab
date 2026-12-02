# Architecture Decision Record

**ADR ID:** ADR-GEN-001  
**Title:** Initial RFAB Generator Technical Direction  
**Status:** Accepted direction  
**Date:** 2026-12-02  
**Decision owner:** Project owner  
**Affected artifacts:** Generator Requirements Specification; Generator Technical Design Review; future generator implementation and framework adapters

## 1. Context

RFAB requires a safe, framework-adaptive project generator. The initial generator requirements left open the implementation language, framework scaffold invocation model, RFAB-owned file manifest, and treatment of user-modified files.

The Generator Technical Design Review v0.1 compared PowerShell 7, Node.js/TypeScript, and Python, and proposed a shared process-runner contract and a non-destructive manifest.

The project owner approved the recommended overall direction. This acceptance records the design direction only; it is not approval of every detailed implementation choice and does not authorize generator implementation.

## 2. Decision drivers

- Keep the first implementation practical for a Windows-first workflow.
- Reuse the existing PowerShell starter-kit as a reference without assuming it is validated.
- Preserve framework-native scaffold behavior and directory conventions.
- Avoid unsafe shell interpolation and untracked filesystem changes.
- Protect user-authored content from silent replacement.
- Keep universal policy separate from adapter-specific behavior.

## 3. Options considered

The technical review considered:
- PowerShell 7.
- Node.js / TypeScript.
- Python.

It also considered a shared scaffold process runner with adapter-owned command definitions, and a versioned manifest for RFAB-managed artifacts.

See the Generator Technical Design Review v0.1 for the comparative analysis.

## 4. Decision

The project accepts the following technical direction for the initial generator design:

1. **Implementation language:** PowerShell 7 is the preferred initial implementation language and runtime. Windows PowerShell 5.1 is not to be treated as an interchangeable supported runtime.
2. **Scaffold invocation:** Framework scaffolds remain native to their respective ecosystems. A shared process-runner abstraction will execute adapter-defined executables and argument lists, capture process results, and validate scaffold output. Exact commands and version bounds remain to be specified and tested.
3. **Manifest location:** RFAB-managed artifact metadata will be stored under .rfab/manifest.json in the project root.
4. **Manifest format and integrity:** The manifest will use a versioned JSON schema. Each managed artifact will have a stable identifier, artifact version, relative path, and SHA-256 content hash, subject to final schema definition.
5. **User modifications:** A hash mismatch is treated as user drift. The generator must preserve the changed file and report a conflict; the manifest does not grant overwrite authority.
6. **Framework-owned files:** The initial design will not modify framework-owned files. Any future patch operation requires a separate, narrowly scoped design and approval.

### Deferred decision

7. **First-release operation scope:** Whether existing-project adoption is included in the first release or deferred remains open. This ADR does not settle that question.

## 5. Consequences

### Positive
- Provides a coherent initial implementation direction.
- Establishes a clear separation between universal process policy and adapter-specific scaffold behavior.
- Makes RFAB artifact ownership explicit without claiming ownership over user edits.
- Reduces the risk of accidental changes to framework-native files.

### Trade-offs and constraints
- PowerShell 7 must be installed and its supported version range must be selected and tested.
- Windows command wrappers and process exit behavior require explicit testing.
- The manifest schema, recovery model, and exact process-runner contract still need detailed design.
- React, Vue, and Angular scaffold commands remain candidates until version-bounded validation is complete.

### Follow-up work
- Publish Generator Requirements Specification v0.2 incorporating this accepted direction.
- Define detailed module boundaries, process result contract, manifest schema, logging, exit codes, and recovery behavior.
- Decide first-release scope for existing-project adoption.
- Review the existing PowerShell starter-kit only after the detailed design is ready.
- Obtain separate implementation authorization before modifying or executing generator code.

## 6. Compatibility and migration

This decision does not change existing frontend projects, adapter drafts, templates, or the existing PowerShell starter-kit. It establishes direction for future generator design only.

No existing generated project is retroactively considered to have an RFAB manifest. No existing file is to be modified as a consequence of this ADR.

## 7. Approval record

| Reviewer/owner | Decision | Date | Notes |
|---|---|---|---|
| Project owner | Approved direction | 2026-12-02 | Approved the overall recommendation; first-release adoption scope remains deferred. |

## 8. References

- Generator Technical Design Review v0.1
- Generator Requirements Specification v0.1
- Generator Requirements Specification v0.2

---

**Governance note:** This ADR accepts technical direction. It does not authorize modifying, executing, or releasing the generator. Those actions require separate approval.
