# Architecture Decision Record

**ADR ID:** ADR-GEN-002  
**Title:** RFAB Generator First-Release Project Scope  
**Status:** Accepted  
**Date:** 2026-12-02  
**Decision owner:** Project owner  
**Affected artifacts:** Generator Requirements Specification; Generator Implementation Design; future generator CLI and adapter acceptance criteria

## 1. Context

The generator requirements identified an unresolved question: should the first release create new projects only, or should it also add RFAB to existing projects?

The project owner clarified the decision by stating that “Adding rfab” was the answer to this open scope question.

## 2. Decision

The first RFAB generator release will support both:

1. Creating new projects using supported framework-native scaffolds.
2. Adding RFAB to existing supported projects.

Existing-project adoption must begin with read-only project detection, compatibility assessment, and a preview of all proposed changes. The generator must obtain explicit user approval before writing any files.

## 3. Required safeguards

- Detection and planning must not execute project scripts or install packages.
- Ambiguous, unsupported, or conflicting project structures must be reported and blocked rather than guessed.
- Initial adoption may create only approved RFAB-owned files and RFAB manifest metadata.
- Framework-owned files, package manifests, lockfiles, source files, and framework configuration remain untouched in the first release.
- Existing files and user modifications must be preserved.
- Hash drift and path collisions must be reported; no silent overwrite or automatic merge is allowed.
- The plan must be revalidated immediately before execution. A materially changed plan requires renewed approval.
- Compatibility is not claimed until adapter-specific tests and evidence pass.

## 4. Consequences

- Existing-project detection and adoption are first-release requirements, not deferred enhancements.
- The generator needs explicit `inspect`, `plan`, `adopt`, and `verify` workflows or equivalent capabilities.
- Adoption safety, collision handling, and non-mutation of framework-owned files are release-blocking acceptance criteria.
- Monorepo and multi-framework project handling remain outside the initial scope unless separately specified.

## 5. Authority boundary

This decision resolves product scope only. It does not approve every detail of the Generator Implementation Design, authorize code changes, authorize execution of the existing starter-kit, authorize package installation, or authorize a release.
