# RFAB React Adapter — Initial Guidance

**Status:** Reconstructed adapter notes — draft for review  
**Maturity:** Guidance only; not a validated starter template  
**Universal standard:** [RFAB v1.0-R](../../docs/architecture/ARCHITECTURE_STANDARD_v1.0-R.md)

## Purpose

Apply RFAB's technology-independent architecture guidance using idiomatic React practices. Confirm current React and toolchain documentation before selecting versions or commands.

## Organization

React projects may use feature-oriented, route-oriented, or hybrid organization. Choose based on application size and ownership. A feature may group components, hooks, local state, tests, and feature-specific data access where that improves cohesion.

Do not require every project to create the same folders. Keep framework entry points and build configuration in the locations expected by the selected tooling.

## Components and behavior

- Prefer components with clear responsibilities and predictable props.
- Use hooks according to React's rules and documented patterns.
- Keep complex business rules and workflows testable outside rendering code where practical.
- Avoid creating generic components before their reuse and contract are understood.
- Make effect dependencies and asynchronous lifecycle behavior explicit.

## State and data

Classify state as local UI, shared client state, URL state, server/cache state, form state, or persisted preference. Select libraries only when project needs justify them. Avoid maintaining duplicate sources of truth.

Validate data received from APIs at runtime where appropriate; TypeScript annotations do not validate network responses.

## Routing, styling, and testing

Choose routing, styling, and test tools based on the selected React stack. Document supported versions and commands. Test user-visible behavior and important feature boundaries, not private component implementation details.

## Setup and verification

Use the official React documentation and the selected framework/build tool's current setup instructions. Verify install, development, test, lint/type-check, and production-build commands for the exact versions in the project.

## Limitations

This file is initial guidance. It does not prescribe a complete React directory tree, select a mandatory state library, or certify compatibility with any particular React release.
