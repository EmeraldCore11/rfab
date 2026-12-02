# RFAB Universal Frontend Architecture Standard — v1.0-R

**Edition:** Reconstructed v1.0-R  
**Status:** RECONSTRUCTED BASELINE — DRAFT FOR REVIEW  
**Authority:** Not yet approved  
**Scope:** Technology-independent frontend architecture guidance  
**Related notice:** [Reconstruction Notice](RECONSTRUCTION_NOTICE.md)  
**Related proposal:** [Architecture Refinements Proposal](../proposals/ARCHITECTURE_REFINEMENTS_PROPOSAL.md)

> **Provenance warning:** The original RFAB v1.0 package is unavailable. This document is newly reconstructed from recorded project direction and must not be treated as an exact copy of the original. Requirements below are proposed reconstructed guidance until the project owner accepts them.

## 1. Purpose

RFAB (Reusable Frontend Architecture Blueprint) provides a reusable, adaptable approach to planning and structuring frontend applications. It aims to improve consistency, maintainability, testability, security, accessibility, and the ability to evolve applications over time.

RFAB is an architecture standard and supporting toolkit. It is not a frontend framework, UI component library, backend platform, or replacement for framework documentation.

## 2. Goals

A project applying RFAB should be able to:

- Establish a clear architecture before implementation becomes difficult to change.
- Organize features and shared capabilities in a way that fits the chosen framework.
- Keep business rules and important application behavior testable outside presentation details where practical.
- Make dependencies and integration boundaries understandable.
- Handle application state, navigation, data access, errors, and configuration deliberately.
- Address security, privacy, accessibility, performance, and reliability as design concerns.
- Document important decisions and project-specific conventions.
- Evolve without requiring wholesale rewrites whenever requirements or technology change.

## 3. Non-goals

RFAB does not:

- Mandate one universal directory tree for every framework.
- Require every application to use the same state-management, routing, styling, data-fetching, or testing library.
- Require micro-frontends, microservices, domain-driven design, or other heavyweight patterns by default.
- Guarantee security, accessibility compliance, performance, or defect-free software merely through adoption.
- Replace product requirements, threat modelling, framework-specific guidance, or professional review.
- Authorize the generator or templates to override the standard or project decisions.

## 4. Conformance language

Until this draft is accepted, its statements are review candidates rather than binding project requirements.

If accepted, the following terms should be interpreted as:

- **MUST:** required for a conforming implementation, unless a documented exception is approved.
- **SHOULD:** recommended; deviations require a reason appropriate to project risk and scale.
- **MAY:** optional.
- **PROJECT DECISION:** must be selected and recorded by the project.
- **EXAMPLE:** illustrative only.

A project should not claim RFAB conformance solely because it was created by a starter generator.

## 5. Core principles

### 5.1 Adapt to the framework

Use the framework's established conventions where they are sound. RFAB defines architectural intent and decision criteria; technology adapters explain how to apply that intent in React, Vue, Angular, or another supported technology.

### 5.2 Prefer clarity over ceremony

Choose the simplest structure that makes responsibilities, dependencies, and change boundaries clear. Do not create empty layers, abstractions, folders, or interfaces without a practical reason.

### 5.3 Organize around capabilities and change

Group related code so that a developer can understand and modify a feature without searching through unrelated parts of the application. The exact grouping strategy is framework- and project-dependent.

### 5.4 Keep important behavior testable

Business rules, validation, transformations, and workflow decisions should be testable without requiring a full browser session wherever practical.

### 5.5 Make dependencies explicit

Identify important external libraries, services, browser capabilities, and internal module dependencies. Avoid hidden coupling and circular dependencies.

### 5.6 Design for change

Prefer stable interfaces at boundaries where replacement or evolution is plausible. Avoid speculative abstraction: introduce indirection when there is a demonstrated need or a meaningful risk to manage.

### 5.7 Treat quality as part of architecture

Security, privacy, accessibility, reliability, performance, and maintainability affect architectural decisions and should not be postponed until release.

## 6. Architecture organization

### 6.1 Responsibility boundaries

A project should be able to explain where the following responsibilities live:

- User interface rendering and interaction.
- Application workflows and coordination.
- Domain or business rules, where the product has meaningful domain logic.
- Data access and external integrations.
- Shared technical utilities and cross-cutting capabilities.
- Configuration, build tooling, and delivery concerns.

These are responsibility categories, not a mandated four-layer architecture or prescribed folder structure. A small application may combine responsibilities. A larger application may separate them more strongly. The four-layer model in proposal P-01 remains a separate proposal and is not approved by this draft.

### 6.2 Feature organization

Where the application has multiple meaningful features, prefer an organization that makes feature ownership and boundaries discoverable.

A feature may contain its own UI, workflow logic, state, data-access code, tests, and documentation when that grouping fits the framework. Cross-feature access should be intentional and use stable, documented interfaces where practical.

Do not assume every project needs a feature directory. Small applications may use a simpler structure until complexity justifies additional boundaries.

### 6.3 Shared code

Shared code should represent genuinely reusable capabilities or stable cross-feature contracts.

- Keep shared modules focused and named for their purpose.
- Avoid using a generic shared/common folder as a dumping ground.
- Avoid moving code into shared solely because it is used twice; consider ownership, coupling, and expected change.
- Document dependencies that cross feature boundaries.
- Avoid circular imports and dependency cycles.

### 6.4 Dependency direction

A project should avoid making core business rules depend directly on UI components or framework-specific rendering details.

Where useful, define interfaces at boundaries so application behavior can be tested or adapted independently. The exact dependency policy must be documented in the project architecture map and adapted to the chosen framework and tooling.

## 7. Frontend application concerns

### 7.1 Presentation and components

Components should have understandable responsibilities and predictable inputs and outputs. Separate complex workflows or business rules from presentation components when doing so improves clarity or testability.

Avoid excessively large components, deeply coupled component trees, and premature component generalization.

### 7.2 Application state

Classify state before choosing how to manage it. Common categories include:

- Local component or view state.
- Shared client-side application state.
- URL or navigation state.
- Server/cache state.
- Form and input state.
- Persisted user preferences or local data.

Use the simplest suitable mechanism supported by the framework. Avoid duplicating the same source of truth across unrelated stores. Document persistence, synchronization, invalidation, and ownership rules where relevant.

### 7.3 Routing and navigation

Choose routing based on application needs and framework conventions. Define route ownership, access checks, navigation behavior, unknown-route handling, and relevant loading/error states.

Do not treat client-side route guards as a substitute for server-side authorization. The backend must enforce access to protected resources.

### 7.4 Data access and APIs

Keep remote data access understandable and avoid scattering transport details throughout presentation code.

Projects should document:

- API or service boundaries.
- Request and response validation expectations.
- Authentication and authorization assumptions.
- Error and retry behavior.
- Caching and invalidation behavior.
- Pagination or streaming behavior where applicable.
- Data ownership and synchronization expectations.

Validate untrusted data at appropriate boundaries. A TypeScript type or compile-time interface alone does not validate runtime data received from an external system.

### 7.5 Forms and user input

Define validation rules close to the relevant domain or workflow and provide usable feedback. Distinguish client-side convenience validation from authoritative server-side validation.

Protect user-entered work from avoidable loss during navigation, network failure, or recoverable errors where the application handles consequential user input.

### 7.6 Configuration and environment

Separate environment-specific configuration from application logic. Document required variables and provide safe example values.

- Never commit secrets, private keys, access tokens, or production credentials.
- Treat all values shipped to a browser as public, even if supplied through build-time environment variables.
- Validate required configuration at startup or build time where practical.
- Document which configuration is public and which must remain server-side.

### 7.7 Error, loading, and empty states

Important user journeys should account for loading, success, empty, validation, failure, offline, and retry states as applicable.

Errors should be useful without exposing secrets, internal stack traces, or sensitive information. Provide recovery actions where possible and preserve user work when reasonably achievable.

### 7.8 Styling and design system

Choose a styling approach consistent with the framework and project needs. Define conventions for design tokens, responsive behavior, theming, component styling, and global styles where relevant.

Avoid unintended global style leakage and duplicated design decisions. A full design system is optional and should be proportionate to product scale.

## 8. Cross-cutting quality

### 8.1 Security and privacy

Frontend code is an untrusted client environment. A project should:

- Never embed secrets or privileged credentials in client-delivered code.
- Treat browser input, URL parameters, local storage, and API responses as untrusted.
- Use established authentication flows and rely on server-side authorization for protected operations.
- Minimize collection and retention of personal or sensitive data.
- Avoid unsafe rendering of untrusted HTML and use framework-supported protections.
- Review third-party packages, permissions, and supply-chain risks.
- Avoid logging tokens, credentials, or unnecessary personal data.
- Define secure handling for redirects, uploads, downloads, and external links where relevant.

Project-specific threat analysis and applicable legal or regulatory requirements remain necessary.

### 8.2 Accessibility

Accessibility should be considered during design and implementation, not only during final testing.

Projects should address semantic structure, keyboard operation, visible focus, accessible names, form labels and errors, color contrast, motion preferences, responsive zoom/reflow, and assistive-technology behavior as applicable.

Select and document a target standard for the product. Automated tools can help identify issues but do not replace manual and assistive-technology testing.

### 8.3 Performance

Set performance expectations appropriate to the product and users. Consider bundle size, code splitting, rendering work, network requests, caching, image/media optimization, and perceived responsiveness.

Measure meaningful user journeys before adopting complex optimization techniques. Record significant performance trade-offs.

### 8.4 Reliability and resilience

Consider slow or interrupted networks, expired sessions, partial failures, duplicate submissions, stale data, and unavailable dependencies where relevant.

Use retries only where safe and bounded. Make operations that may be repeated safe where the backend and product semantics require it. Do not imply success before an operation has been confirmed.

### 8.5 Maintainability

Use consistent naming, formatting, linting, type checking where supported, and clear documentation. Keep modules cohesive and avoid unnecessary coupling. Record non-obvious decisions and known limitations.

## 9. Testing and verification

Choose tests based on behavior, risk, and project scale. Common levels include:

- Unit tests for isolated logic.
- Component tests for UI behavior and accessibility-relevant interactions.
- Integration tests for module, API, and service boundaries.
- End-to-end tests for critical user journeys.
- Static checks such as type checking, linting, and formatting.
- Build verification and dependency/security checks where appropriate.

Test observable behavior rather than implementation details wherever practical. Prioritize critical workflows, permissions, data handling, error recovery, and regression-prone areas.

Do not apply a universal code-coverage percentage without a project-specific rationale. Record what is tested, what is not tested, and any accepted risk.

## 10. Documentation

A maintained application should provide documentation proportionate to its complexity. The RFAB supporting templates are intended to help record:

- Project purpose, scope, technology choices, and constraints.
- Architecture map and important module boundaries.
- Feature responsibilities and integration points.
- Environment configuration without secrets.
- Important architecture decisions.
- Setup, test, build, and release procedures.
- Known limitations and operational considerations.

Documentation should describe the actual implementation. Update it when architecture or important workflows change.

## 11. Delivery and release readiness

Before release, verify the project-specific checks selected for its risk and scale. At minimum, consider:

- A reproducible dependency installation and build.
- Required automated tests and static checks.
- No accidental secrets or sensitive debug data in the release.
- Correct environment configuration.
- Critical user journeys and error states.
- Accessibility and responsive behavior.
- Dependency and known vulnerability review.
- Release notes, versioning, and rollback or recovery considerations appropriate to the deployment.

A checklist records verification; it does not itself prove that a system is safe or fit for release.

## 12. Technology adapters

The universal standard defines shared architectural intent. Each technology adapter should explain how to apply that intent using idiomatic framework practices.

Adapters should document, at minimum:

- Supported framework and toolchain versions.
- Recommended project organization and naming.
- Component and feature conventions.
- State-management and data-fetching decision guidance.
- Routing conventions.
- Testing tools and commands.
- Build, configuration, and environment handling.
- Accessibility and performance considerations.
- Known limitations and compatibility notes.

React, Vue, and Angular adapters must not be forced into identical source layouts. A recommendation that is specific to one framework belongs in that framework's adapter, not in the universal standard.

## 13. Tailoring and exceptions

A project may need to deviate from general guidance because of framework constraints, legacy systems, team capability, delivery risk, or product requirements.

Important deviations should record:

- The guidance being varied.
- The reason and scope.
- Risks and mitigations.
- The responsible owner.
- Conditions for review or removal.

Do not use tailoring as a reason to ignore security, privacy, accessibility, or legal obligations.

## 14. Relationship to the generator and templates

The generator and starter templates are implementation aids. They should embody documented, accepted standards and adapter decisions, but they are not the authority for architecture policy.

Generated output must be reviewable and should not overwrite framework-generated source or user content unexpectedly. Generator behavior, supported tool versions, and template compatibility should be documented and tested separately.

This draft does not approve, validate, or authorize execution of the previously developed PowerShell starter-kit generator.

## 15. Versioning and change management

This reconstructed document is identified as v1.0-R to distinguish it from the unavailable original v1.0 package.

Substantive changes should be recorded with:

- A clear description and rationale.
- The affected standard sections and adapters/templates.
- Compatibility and migration impact.
- Review and approval status.
- A version or revision identifier.

The independent versioning approach in proposal P-08 remains proposed, not approved.

## 16. Open review items

The following matters require explicit review before this draft can be accepted:

1. Confirm whether the goals and non-goals accurately represent the intended RFAB scope.
2. Confirm the responsibility-boundary and dependency guidance.
3. Decide whether to adopt any of proposals P-01 through P-08. They remain separate proposals.
4. Confirm the minimum documentation and quality expectations for a conforming project.
5. Confirm initial supported frameworks and versions in the adapters.
6. Confirm whether additional framework families should be in scope.
7. Identify any missing requirements from the unavailable original v1.0 package.

## 17. Change history

| Edition | Status | Description |
|---|---|---|
| v1.0 | Original source unavailable | Previously recorded 14-file package; exact contents not available for comparison |
| v1.0-R | Draft for review | Reconstructed universal standard; not an exact restoration and not yet approved |
