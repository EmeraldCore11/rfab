# RFAB Release Readiness Checklist

**Status:** Reconstructed template — draft  
**Purpose:** Record release verification appropriate to the application and release risk.

> This checklist is a prompt for evidence-based review, not a guarantee of release safety. Mark items N/A only with a brief reason.

## 1. Build and source integrity

- [ ] Correct release branch, tag, and commit identified.
- [ ] Clean dependency installation succeeds.
- [ ] Production build succeeds.
- [ ] No unintended generated files, debug code, or local-only configuration included.
- [ ] Source changes reviewed.

## 2. Quality checks

- [ ] Formatting and lint checks pass.
- [ ] Type checking passes where configured.
- [ ] Required unit/component tests pass.
- [ ] Required integration tests pass.
- [ ] Critical end-to-end journeys pass.
- [ ] Known failing or skipped tests are documented with risk owner.

## 3. Security and privacy

- [ ] No secrets or credentials are present in source or client bundle.
- [ ] Dependency and vulnerability review completed.
- [ ] Authentication and authorization assumptions verified with the responsible backend.
- [ ] Untrusted input and runtime data validation reviewed.
- [ ] Sensitive data handling and logging reviewed.
- [ ] Relevant security findings have owners and dispositions.

## 4. Accessibility and usability

- [ ] Keyboard navigation and visible focus reviewed.
- [ ] Accessible names, labels, and error feedback reviewed.
- [ ] Contrast, zoom/reflow, and responsive layouts reviewed.
- [ ] Relevant screen-reader or assistive-technology checks completed.
- [ ] Motion and interaction preferences considered.

## 5. Reliability and performance

- [ ] Loading, empty, error, and recovery states checked.
- [ ] Network failure and retry behavior reviewed where relevant.
- [ ] Critical user data is not lost in expected recoverable failures.
- [ ] Performance of important journeys reviewed against project goals.
- [ ] Monitoring or telemetry is configured without unnecessary sensitive data.

## 6. Configuration and deployment

- [ ] Target environment and configuration verified.
- [ ] Required public configuration values are correct.
- [ ] Server-side secrets are managed outside the frontend bundle.
- [ ] Deployment and rollback/recovery procedures are understood.
- [ ] Migration or compatibility steps are documented.

## 7. Communication and approval

- [ ] Release notes prepared.
- [ ] Known limitations and user impact documented.
- [ ] Support/operations owners informed where appropriate.
- [ ] Required project-specific approvals obtained.

## 8. Release record

- **Application/version:**
- **Commit/tag:**
- **Environment:**
- **Release owner:**
- **Verification date:**
- **Approver(s):**
- **Outstanding risks and owners:**
- **Release decision:** (go / no-go / conditional)
- **Decision rationale:**
