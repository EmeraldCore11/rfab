# RFAB Architecture Refinement Proposal

**Status:** PROPOSED — NOT APPROVED  
**Target:** Candidate RFAB v1.2 refinement  
**Baseline:** RFAB v1.0 Universal Architecture Standard  
**Decision authority:** Project owner

## 1. Purpose

This proposal identifies refinements intended to make the Reusable Frontend Architecture Blueprint easier to apply across different frontend technologies while retaining flexibility. It is a proposal for review, not a replacement for the v1.0 standard.

No recommendation in this document changes the baseline until explicitly approved and incorporated into a versioned release.

## 2. Design constraints

The refined standard should:

- Remain technology-neutral at its core.
- Adapt to React, Vue, Angular, and other supported technologies without forcing identical folder structures.
- Scale from small applications to complex modular products.
- Define boundaries and decision criteria rather than mandate unnecessary ceremony.
- Keep framework-specific conventions in adapters.
- Make security, accessibility, reliability, and testability explicit quality concerns.
- Preserve a clear distinction between guidance, requirements, examples, and optional practices.

## 3. Proposed refinements

### P-01 — Conceptual architecture layers

**Recommendation:** Define four conceptual layers:

1. **Presentation:** screens, components, routing, styling, and user interaction.
2. **Application:** use cases, orchestration, workflows, and application-level state coordination.
3. **Domain:** business concepts, rules, invariants, and domain-level behavior.
4. **Infrastructure:** network clients, persistence, browser APIs, telemetry, and external integrations.

These are conceptual responsibility boundaries, not mandatory directory names. A small application may combine or simplify them. A framework adapter must map them to idiomatic framework conventions.

**Reason:** A shared vocabulary helps teams reason about dependencies without imposing one universal folder tree.

### P-02 — Dependency direction and module boundaries

**Recommendation:** Establish explicit dependency rules:

- Dependencies should point toward stable policy and domain abstractions rather than allowing domain logic to depend on UI or infrastructure details.
- Cross-feature access should use documented public interfaces.
- Avoid circular dependencies.
- Keep shared code small and intentional; do not use a shared folder as a dumping ground.
- Treat module boundaries as proportionate to project complexity.
- Document justified exceptions.

**Reason:** Clear boundaries reduce accidental coupling and make features easier to test, replace, and maintain.

### P-03 — Project profiles

**Recommendation:** Define three adoption profiles:

| Profile | Intended use | Suggested governance |
|---|---|---|
| Minimal | Small apps, prototypes, focused tools | Essential conventions and basic quality checks |
| Standard | Typical maintained applications | Feature organization, explicit boundaries, tests, accessibility and release checks |
| Advanced | Large, long-lived or multi-team applications | Stronger module contracts, dependency governance, ADRs and automated policy checks |

**Suggested default:** Standard, with the ability to move up or down based on actual project needs.

These profiles should define minimum expectations, not require a project to create empty folders or artificial abstractions.

### P-04 — Security, reliability, and accessibility

**Recommendation:** Make cross-cutting quality expectations visible in the standard:

- Validate untrusted input at appropriate boundaries.
- Keep secrets out of source control and client bundles.
- Apply least privilege to external integrations and build/deployment credentials.
- Handle loading, empty, error, offline, and retry states deliberately.
- Avoid losing user work during recoverable failures.
- Provide accessible semantics, keyboard operation, focus management, and appropriate contrast.
- Treat privacy and data minimization as design concerns.
- Document project-specific threat and compliance needs where relevant.

The standard should provide practical baseline guidance without claiming that a checklist alone guarantees security or accessibility compliance.

### P-05 — Testing and quality controls

**Recommendation:** Define a layered quality model:

- Unit tests for isolated logic.
- Component tests for user-interface behavior.
- Integration tests for boundaries and workflows.
- End-to-end tests for critical user journeys.
- Static checks such as type checking, linting, and formatting.
- Build verification and dependency/security review where appropriate.

Projects should select checks according to risk and scale. Do not impose a universal coverage percentage without evidence that it is useful for the project.

### P-06 — Architecture decisions and dependency register

**Recommendation:** Use lightweight Architecture Decision Records (ADRs) for consequential choices. Maintain a dependency register for major runtime, build, test, and integration dependencies.

An ADR should record context, decision, alternatives, consequences, status, and review/replacement history. A dependency register should identify purpose, owner, update approach, and risk where appropriate.

### P-07 — Separate standard, adapters, and generator

**Recommendation:** Maintain clear boundaries between:

- **Universal standard:** technology-neutral principles and requirements.
- **Technology adapters:** framework-specific mappings and conventions.
- **Generator/templates:** executable scaffolding and starter files.

The generator should consume adapter-specific decisions rather than becoming the source of architecture policy.

### P-08 — Independent versioning

**Recommendation:** Version these artifacts independently:

- Universal standard.
- Technology adapters.
- Generator.
- Starter templates.
- Example projects.

Document compatibility between them. A template update should not silently imply a change to the universal standard.

## 4. Risks and safeguards

| Risk | Safeguard |
|---|---|
| Four layers become mandatory folder bureaucracy | Keep layers conceptual; allow profile-based simplification |
| Shared abstractions become over-engineered | Require demonstrated reuse or a clear boundary need |
| Profiles become rigid tiers | Permit tailoring and documented exceptions |
| Security checklist creates false confidence | State that project-specific threat analysis and verification remain necessary |
| Testing guidance becomes an arbitrary coverage target | Emphasize risk-based test selection and meaningful behavior coverage |
| Generator dictates architecture | Keep policy in the standard and mappings in adapters |
| Independent versions become confusing | Publish a compatibility matrix |

## 5. Decisions requested

The owner is asked to review and decide separately on:

- P-01: Four conceptual layers.
- P-02: Dependency and module-boundary rules.
- P-03: Minimal, Standard, and Advanced profiles.
- P-04: Security, reliability, and accessibility expectations.
- P-05: Layered testing and quality model.
- P-06: ADR and dependency-register practices.
- P-07: Separation of standard, adapters, and generator.
- P-08: Independent artifact versioning.

No item is approved merely because it appears in this proposal.

## 6. Change history

| Version | Status | Change |
|---|---|---|
| 0.1 | Proposed | Initial set of eight architecture refinement recommendations |
