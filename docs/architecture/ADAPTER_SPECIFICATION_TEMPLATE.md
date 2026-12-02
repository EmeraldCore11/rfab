# RFAB Framework Adapter Specification Template

**Status:** Template — not an approved adapter  
**Document version:** 0.1  
**Last reviewed:** YYYY-MM-DD  
**Owner:** TBD  
**Normative authority:** RFAB architecture standard, once approved; this template does not override it.

## 1. Purpose and scope
- Framework and adapter identifier:
- Adapter purpose:
- In-scope application types:
- Explicit exclusions:
- Relationship to RFAB universal concepts:

## 2. Reference stack
Record the reference stack used for the first generator target. A reference stack is a supported implementation choice, not a universal framework mandate.

| Concern | Selected tool / approach | Version policy | Rationale |
|---|---|---|---|
| Framework | | | |
| Language | | | |
| Runtime | | | |
| Build / application tool | | | |
| Package manager | | | |
| Routing | | | |
| State management | | | |
| Styling | | | |
| Unit / component tests | | | |
| End-to-end tests | | | |
| Lint / formatting | | | |

## 3. Compatibility policy
- Supported framework versions:
- Supported runtime versions:
- Supported build-tool versions:
- Supported package managers:
- Compatibility matrix location:
- Verification date and method:
- End-of-support / upgrade policy:

Do not claim compatibility from documentation alone. Distinguish documented compatibility from versions actually tested by RFAB.

## 4. Official sources
List primary documentation for framework setup, project structure, routing, state, testing, accessibility, security, build, and version compatibility. Record access/review date.

## 5. Native scaffold and project layout
- Official scaffold command:
- Required prompts/options:
- Expected baseline files:
- Framework-native source layout:
- RFAB additions and their locations:
- Files RFAB must never overwrite:
- How existing projects are detected and handled:

Preserve framework conventions. Do not impose a shared folder tree across frameworks.

## 6. RFAB concept mapping
For each concept, document the native implementation pattern, recommended location, and whether the mapping is required, optional, or not applicable:
- Application entry and composition
- Feature / domain boundaries
- Shared UI and utilities
- Routing and navigation
- State and data ownership
- API / network access
- Validation and forms
- Error and loading states
- Configuration and environment variables
- Authentication / authorization integration points
- Accessibility
- Security and privacy
- Performance
- Logging / observability
- Tests
- Documentation and release metadata

## 7. Dependency policy
- Runtime dependencies:
- Development dependencies:
- Optional integrations:
- Dependency selection criteria:
- Version pinning / ranges:
- License and maintenance checks:
- Dependency update process:
- Prohibited or discouraged patterns:

## 8. Configuration and secrets
- Framework-specific public environment-variable prefix:
- Build-time versus runtime configuration:
- Public browser variables warning:
- Server-only secret handling:
- Example files and exclusions:
- Validation of required configuration:

Never place private credentials or server secrets in browser-delivered bundles.

## 9. Scripts and developer workflow
Document exact scripts and expected outcomes for install, development, type-check, lint, unit tests, end-to-end tests, production build, and preview. Mark optional scripts clearly.

## 10. Testing and acceptance
Define repeatable acceptance checks for:
- Fresh scaffold creation
- Dependency installation
- Development server startup
- Type checking
- Linting
- Unit/component tests
- End-to-end smoke test
- Production build
- Accessibility baseline
- Configuration safety
- Generator idempotence and collision handling

For each check, record command, expected result, evidence, and last verified environment.

## 11. Generator contract
- Inputs and defaults:
- Scaffold invocation:
- RFAB files added:
- Collision detection:
- Overwrite policy (default must be non-destructive):
- Existing Git repository handling:
- Network/package installation behavior:
- Failure cleanup / recovery:
- Exit codes and logs:
- Dry-run behavior:
- Windows / PowerShell considerations:

## 12. Migration and maintenance
- Framework upgrade procedure:
- RFAB adapter versioning:
- Breaking-change policy:
- Migration notes:
- Deprecations:
- Known limitations:

## 13. Open decisions and risks
List unresolved questions, decision owners, impact, and proposed resolution. Proposals remain proposals until explicitly accepted.

## 14. Change history
| Version | Date | Change | Status |
|---|---|---|---|
| 0.1 | YYYY-MM-DD | Initial adapter specification draft | Draft |
