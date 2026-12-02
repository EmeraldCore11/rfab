# Reusable Frontend Architecture Blueprint (RFAB)

RFAB is a reusable, framework-adaptive architecture standard and toolkit for planning, structuring, generating, and maintaining frontend applications.

Its purpose is to provide consistent engineering guidance while respecting the conventions and strengths of different frontend technologies. RFAB is intended to support React, Vue, Angular, and potentially additional technologies through separate adapters.

## Current project status

**Current workstream:** Architecture-documentation  
**Current documentation edition:** Reconstructed v1.0-R — draft for review  
**Approval status:** Not yet approved  
**Generator status:** Existing starter-kit work is unvalidated; generator implementation is not currently ready to proceed against the reconstructed draft.

The original v1.0 documentation ZIP is unavailable. The current v1.0-R documents are reconstructed work products, not exact copies of the original package.

Do not treat draft documentation as an approved release or assume that documentation approval authorizes implementation.

## Start here

1. [Reconstruction Notice](docs/architecture/RECONSTRUCTION_NOTICE.md)
2. [Universal Architecture Standard v1.0-R](docs/architecture/ARCHITECTURE_STANDARD_v1.0-R.md)
3. [Architecture Review](docs/reviews/ARCHITECTURE_REVIEW_v1.0-R.md)
4. [Project Setup Guide](docs/PROJECT_SETUP_GUIDE.md)
5. [Technology Adapter Guide](docs/TECHNOLOGY_ADAPTERS.md)
6. [Architecture Documentation Index](docs/architecture/README.md)
7. [Cross-Adapter Architecture Review](docs/reviews/CROSS_ADAPTER_ARCHITECTURE_REVIEW_v0.1.md)

## Framework adapter specifications

The first adapter specifications are drafts, not approved standards or tested starter projects:

- [Adapter Specification Template](docs/architecture/ADAPTER_SPECIFICATION_TEMPLATE.md)
- [React Adapter Specification v0.2](docs/architecture/adapters/REACT_ADAPTER_SPECIFICATION_v0.2.md)
- [Vue Adapter Specification v0.2](docs/architecture/adapters/VUE_ADAPTER_SPECIFICATION_v0.2.md)
- [Angular Adapter Specification v0.2](docs/architecture/adapters/ANGULAR_ADAPTER_SPECIFICATION_v0.2.md)
- [Generator Requirements Specification v0.2](docs/architecture/GENERATOR_REQUIREMENTS_SPECIFICATION_v0.2.md) — incorporates the accepted technical direction; remaining details are still under review.\n- [Generator Requirements Specification v0.1](docs/architecture/GENERATOR_REQUIREMENTS_SPECIFICATION_v0.1.md) — retained historical draft.

The v0.1 adapter drafts are retained as historical review artifacts. The v0.2 documents are revised drafts, not approved or validated implementations.

The React document deliberately defines React + Vite as a constrained SPA reference target. It does not claim Vite is the universal recommendation for React applications.

## Generator design review

- [Generator Technical Design Review v0.1](docs/reviews/GENERATOR_TECHNICAL_DESIGN_REVIEW_v0.1.md) — comparative technical analysis; its recommended direction was accepted in ADR-GEN-001.

## Generator design decision\n\n- [ADR-GEN-001 — Initial Generator Technical Direction](docs/architecture/decisions/ADR-GEN-001-generator-technical-direction.md) — accepts the initial technical direction; it does not authorize implementation.\n\n## Existing technology adapter notes

- [React adapter notes](templates/react/README.md)
- [Vue adapter notes](templates/vue/README.md)
- [Angular adapter notes](templates/angular/README.md)

These are initial guidance documents, not tested starter projects or guarantees of compatibility with every framework version.

## Universal project templates

- [Project Profile](templates/universal/PROJECT_PROFILE.md)
- [Architecture Map](templates/universal/ARCHITECTURE_MAP.md)
- [Feature Template](templates/universal/FEATURE_TEMPLATE.md)
- [Release Readiness Checklist](templates/universal/RELEASE_CHECKLIST.md)
- [Environment Example](templates/universal/.env.example)
- [Git Ignore Template](templates/universal/.gitignore)

## Architecture governance

- [v1.0 source inventory](docs/architecture/V1.0_SOURCE_INVENTORY.md)
- [Cross-Adapter Architecture Review](docs/reviews/CROSS_ADAPTER_ARCHITECTURE_REVIEW_v0.1.md)
- [Architecture Decision Record template](docs/architecture/DECISION_RECORD_TEMPLATE.md)
- [Proposal-to-reconstruction crosswalk](docs/architecture/PROPOSAL_RECONSTRUCTION_CROSSWALK_v1.0-R.md)
- [Acceptance Evidence Guide](docs/architecture/ACCEPTANCE_EVIDENCE_GUIDE_v1.0-R.md)
- [Architecture refinement proposal](docs/proposals/ARCHITECTURE_REFINEMENTS_PROPOSAL.md)

Items in the refinement proposal remain proposals unless separately approved.

## Repository organization

The intended repository separates:

- **Universal documentation:** framework-independent architecture and governance.
- **Adapters:** framework-specific mapping and conventions.
- **Generator:** project creation and automation.
- **Templates:** reusable project and documentation files.
- **Examples and tests:** reference projects and verification.

The exact directory and release organization may evolve through reviewed decisions. Branches are workstreams; the long-term product components belong in the repository's directory structure.

## Contribution and change principles

- Preserve historical and accepted baselines.
- Label reconstructed material, proposals, and approved requirements clearly.
- Prefer framework-native conventions over forced uniformity.
- Keep generator behavior traceable to accepted standards and adapter specifications.
- Test executable examples and generated projects before claiming they work.
- Document compatibility, limitations, and migration impacts.
- Do not merge work into main or publish an approved release without the required review and authorization.

## License and contribution policy

License, contribution terms, and formal release policy have not yet been established in this reconstructed documentation workstream. Do not assume permissions beyond those provided by the repository's current GitHub configuration and any license file that may be added separately.
