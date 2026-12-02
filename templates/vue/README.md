# RFAB Vue Adapter — Initial Guidance

**Status:** Reconstructed adapter notes — draft for review  
**Maturity:** Guidance only; not a validated starter template  
**Universal standard:** [RFAB v1.0-R](../../docs/architecture/ARCHITECTURE_STANDARD_v1.0-R.md)

## Purpose

Apply RFAB's technology-independent architecture guidance using idiomatic Vue practices. Confirm current Vue and toolchain documentation before selecting versions or commands.

## Organization

Use Vue's established project conventions and Single-File Components where appropriate. Feature-oriented grouping, route-oriented grouping, or a hybrid may be suitable depending on application size and ownership.

Keep components, composables, feature-specific state, tests, and data-access code together when doing so improves cohesion. Do not create folders merely to imitate another framework's architecture.

## Components and behavior

- Use Vue component conventions and the Composition API where appropriate.
- Keep component responsibilities clear and props/events predictable.
- Use composables for reusable stateful behavior when their contracts are clear.
- Keep complex business rules and workflows testable outside view rendering where practical.
- Avoid premature abstraction and unnecessary global state.

## State and data

Distinguish local component state, shared application state, URL state, server/cache state, form state, and persisted preferences. Choose state tooling based on actual needs.

Validate external data at runtime where appropriate. Static TypeScript types alone do not validate API responses.

## Routing, styling, and testing

Choose routing, styling, and test tools consistent with the selected Vue stack. Document supported versions and commands. Test user-visible behavior and important feature boundaries.

## Setup and verification

Use official Vue documentation and the current instructions for the selected build tooling. Verify install, development, test, lint/type-check, and production-build commands against the exact project versions.

## Limitations

This file is initial guidance. It does not prescribe a complete Vue directory tree, require a particular state library, or certify compatibility with any specific Vue release.
