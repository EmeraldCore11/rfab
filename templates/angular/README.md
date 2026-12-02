# RFAB Angular Adapter — Initial Guidance

**Status:** Reconstructed adapter notes — draft for review  
**Maturity:** Guidance only; not a validated starter template  
**Universal standard:** [RFAB v1.0-R](../../docs/architecture/ARCHITECTURE_STANDARD_v1.0-R.md)

## Purpose

Apply RFAB's technology-independent architecture guidance using idiomatic Angular practices. Confirm current Angular documentation and the selected version's conventions before implementation.

## Organization

Follow Angular's application structure and established conventions. Feature areas commonly belong within the application source tree, such as under `src/app`, with routing and shared capabilities organized according to the application design.

Do not impose generic root-level `src/features` and `src/shared` directories if they conflict with the chosen Angular conventions. Organize by feature and responsibility in a way that supports lazy loading, clear ownership, and maintainable boundaries.

## Components and behavior

- Follow current Angular component and application configuration patterns.
- Use dependency injection intentionally and keep service responsibilities clear.
- Separate complex domain/workflow behavior from presentation where practical.
- Keep component inputs, outputs, and public APIs understandable.
- Use the framework's recommended patterns for reactive and asynchronous behavior for the supported version.

## State and data

Distinguish local component state, shared application state, URL state, server/cache state, form state, and persisted preferences. Select state-management tools proportionately.

Use Angular's HTTP and validation patterns as appropriate, and validate untrusted runtime data at external boundaries. Static TypeScript types do not validate API responses.

## Routing, forms, styling, and testing

Use Angular's routing, forms, styling, and testing conventions for the supported version. Document any additional libraries and why they are needed. Test component behavior, service boundaries, and critical user journeys.

## Setup and verification

Use the official Angular setup and update guidance. Verify install, development, test, lint/type-check, and production-build commands for the selected Angular version and workspace configuration.

## Limitations

This file is initial guidance. It does not pin an Angular version, prescribe a complete workspace layout, or certify compatibility with a particular Angular release.
