# RFAB Technology Adapter Guide — v1.0-R

**Status:** RECONSTRUCTED GUIDANCE — DRAFT FOR REVIEW  
**Edition:** v1.0-R  
**Authority:** Not yet approved  
**Related standard:** [Universal Frontend Architecture Standard](architecture/ARCHITECTURE_STANDARD_v1.0-R.md)

> This guide is newly reconstructed. It is not verified against the unavailable original v1.0 package. Framework-specific recommendations must be checked against current official documentation before use.

## 1. Purpose and boundary

The universal RFAB standard defines shared architectural intent. A technology adapter translates that intent into conventions that fit a particular framework and its ecosystem.

An adapter is guidance, not a competing architecture standard. It should not force React, Vue, and Angular into identical folders, state models, or tooling.

## 2. Required adapter contents

Each maintained adapter should document:

1. Supported framework and language versions.
2. Official project creation and upgrade guidance.
3. Idiomatic source organization.
4. Feature and component conventions.
5. State ownership and management options.
6. Routing and navigation conventions.
7. Data access, runtime validation, and error handling.
8. Styling and design-system integration.
9. Testing tools and representative test levels.
10. Accessibility and performance considerations.
11. Environment configuration and build behavior.
12. Commands for install, development, test, build, and lint/type check.
13. Known limitations and compatibility information.

Version-specific instructions must identify the version range they were checked against. Avoid vague claims such as "latest" in long-lived documentation.

## 3. React adapter direction

React applications should follow current React conventions and the selected build framework/toolchain. The adapter should explain component composition, hooks, state ownership, routing, data access, and testing in the context of the chosen stack.

Possible organization approaches include feature-oriented modules, route-oriented modules, or a hybrid. The adapter should explain trade-offs rather than mandate one tree for every React project.

See [React adapter notes](../templates/react/README.md).

## 4. Vue adapter direction

Vue applications should use Vue's idiomatic component model and conventions, including Single-File Components where appropriate. The adapter should explain Composition API usage, composables, state ownership, routing, data access, and testing.

Feature grouping should fit Vue and the selected build tool. Do not transplant React-specific conventions or require React-style hooks.

See [Vue adapter notes](../templates/vue/README.md).

## 5. Angular adapter direction

Angular applications should follow Angular's application and feature conventions, including its established application configuration, dependency injection, routing, forms, and testing patterns.

The adapter should explain standalone components and other current Angular patterns for the supported version. Avoid imposing generic `src/features` and `src/shared` directories where Angular's `src/app` conventions are more appropriate.

See [Angular adapter notes](../templates/angular/README.md).

## 6. Adapter selection and tailoring

Select an adapter based on the framework actually used. If a project combines frameworks or uses a meta-framework, document which adapter applies to each application boundary and any special integration rules.

A project may tailor recommendations for legacy constraints or product needs. Record significant deviations and their rationale.

## 7. Compatibility and maintenance

Each adapter should maintain a compatibility record with:

- Adapter edition.
- Framework and language versions covered.
- Supported build/test tooling.
- Compatible universal standard edition.
- Last verification date.
- Known incompatibilities or migration notes.

Do not imply compatibility merely because the adapter documentation exists. Verify commands and examples against the stated toolchain.

## 8. Current adapter maturity

The React, Vue, and Angular documents in this repository are initial reconstructed guidance. They are not yet tested starter templates, certified implementations, or guarantees of compatibility with every framework version.

## 9. Future adapter acceptance checklist

- [ ] Scope and supported versions are explicit.
- [ ] Official framework conventions are followed.
- [ ] Universal requirements are mapped to framework practices.
- [ ] Example organization is idiomatic, not mechanically identical across frameworks.
- [ ] Commands are verified against the stated versions.
- [ ] Testing and accessibility guidance is practical.
- [ ] Limitations and migration concerns are recorded.
- [ ] Compatibility with the universal standard is reviewed.
