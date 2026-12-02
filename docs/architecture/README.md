# RFAB Architecture Documentation

**Workstream:** Architecture documentation  
**Branch:** Architecture-documentation  
**Repository:** [EmeraldCore11/rfab](https://github.com/EmeraldCore11/rfab)

## Document status

| Document | Status | Authority |
|---|---|---|
| Original RFAB v1.0 standard | Source artifact unavailable | Historical baseline; exact contents not recovered |
| Reconstruction notice | Recorded | Explains provenance and review controls for v1.0-R |
| Universal Architecture Standard v1.0-R | Draft for review | Reconstructed guidance; not yet approved |
| Project setup guide v1.0-R | Draft for review | Reconstructed guidance |
| Technology adapter guide v1.0-R | Draft for review | Reconstructed guidance |
| Universal templates | Draft for review | Reconstructed working templates |
| Adapter specification template | Working template | Defines required adapter documentation; not an approved standard |
| React, Vue, Angular adapter specifications v0.1 | Historical drafts | Retained; superseded for current review by v0.2 |
| React, Vue, Angular adapter specifications v0.2 | Revised drafts | Not approved; not validated starter templates |
| Generator Requirements Specification v0.1 | Historical draft | Retained; superseded for current requirements review by v0.2 |
| Generator Requirements Specification v0.2 | Draft | Accepted technical direction and first-release project scope recorded; detailed requirements remain open; no implementation authorization |
| Generator Implementation Design v0.1 | Design draft | Covers new-project creation and existing-project adoption; not approved for implementation |
| ADR-GEN-002 | Accepted | First release supports both new-project creation and existing-project adoption; adoption requires read-only assessment, preview, and explicit approval |
| Generator Implementation Design v0.1 | Design draft | Covers new-project creation and existing-project adoption; not approved for implementation |
| ADR-GEN-002 | Accepted | First release supports both new-project creation and existing-project adoption; adoption requires read-only assessment, preview, and explicit approval |
| ADR-GEN-001 | Accepted direction | Records accepted initial generator technical direction; does not authorize implementation |
| Generator Technical Design Review v0.1 | Proposed recommendations | Not approved; no implementation authorization |
| Architecture review v1.0-R | Findings recorded | Review only; does not approve the standard |
| Cross-adapter architecture review v0.1 | Review complete | Recommendations only; adapter and generator decisions remain unapproved |
| Proposal-to-reconstruction crosswalk | Working governance aid | Clarifies proposal status; does not approve proposals |
| Acceptance evidence guide | Draft for review | Review aid; not a certification scheme |
| Architecture refinement proposal | Proposed | Discussion only; not approved |
| Decision record template | Working template | Process aid; does not approve decisions |

## Start here

1. Read the [Reconstruction Notice](RECONSTRUCTION_NOTICE.md).
2. Review the [Universal Architecture Standard v1.0-R](ARCHITECTURE_STANDARD_v1.0-R.md).
3. Read the [Architecture Review](../reviews/ARCHITECTURE_REVIEW_v1.0-R.md) before planning generator work.
4. Use the [Project Setup Guide](../PROJECT_SETUP_GUIDE.md) for a new application.
5. Review the [Technology Adapter Guide](../TECHNOLOGY_ADAPTERS.md).
6. Review the framework-specific adapter specifications before any adapter implementation.
7. Use the universal templates to document each application.

## Supporting documents

- [v1.0 source inventory](V1.0_SOURCE_INVENTORY.md) — known original package manifest; not a substitute for original contents.
- [Decision Record Template](DECISION_RECORD_TEMPLATE.md) — record consequential architecture choices.
- [Proposal-to-Reconstruction Crosswalk](PROPOSAL_RECONSTRUCTION_CROSSWALK_v1.0-R.md) — distinguishes reconstructed guidance from unapproved proposal items.
- [Acceptance Evidence Guide](ACCEPTANCE_EVIDENCE_GUIDE_v1.0-R.md) — evidence prompts for reviewing architecture adoption.
- [Cross-Adapter Architecture Review](../reviews/CROSS_ADAPTER_ARCHITECTURE_REVIEW_v0.1.md) — compares the React, Vue, and Angular drafts and records readiness findings.
- [Generator Requirements Specification v0.2](GENERATOR_REQUIREMENTS_SPECIFICATION_v0.2.md) — current draft incorporating accepted technical direction and first-release scope; detailed requirements remain open.
- [Generator Implementation Design v0.1](GENERATOR_IMPLEMENTATION_DESIGN_v0.1.md) — proposed engineering blueprint for new-project creation and existing-project adoption; no implementation authorization.
- [ADR-GEN-002](decisions/ADR-GEN-002-first-release-project-scope.md) — accepted first-release scope: create new projects and adopt existing supported projects, with read-only assessment and explicit approval.
- [Generator Requirements Specification v0.1](GENERATOR_REQUIREMENTS_SPECIFICATION_v0.1.md) — historical initial draft.
- [ADR-GEN-001](decisions/ADR-GEN-001-generator-technical-direction.md) — accepted initial technical direction; no implementation authorization.
- [Generator Technical Design Review v0.1](../reviews/GENERATOR_TECHNICAL_DESIGN_REVIEW_v0.1.md) — comparative technical analysis; its recommended direction is recorded as accepted in ADR-GEN-001.
- [Adapter Specification Template](ADAPTER_SPECIFICATION_TEMPLATE.md) — common documentation contract for framework adapters.
- [Architecture Refinement Proposal](../proposals/ARCHITECTURE_REFINEMENTS_PROPOSAL.md) — P-01 through P-08 remain unapproved proposals.

## Framework adapter specifications

- [React Adapter Specification v0.2](adapters/REACT_ADAPTER_SPECIFICATION_v0.2.md) — React + TypeScript + Vite SPA target.
- [Vue Adapter Specification v0.2](adapters/VUE_ADAPTER_SPECIFICATION_v0.2.md) — Vue + TypeScript + create-vue + Vite target.
- [Angular Adapter Specification v0.2](adapters/ANGULAR_ADAPTER_SPECIFICATION_v0.2.md) — Angular CLI + TypeScript target.
- Historical v0.1 adapter drafts remain available alongside these revised drafts.

These documents define candidate reference stacks and acceptance checks. They do not establish tested compatibility or authorize generator implementation.

## Universal templates

- [Project Profile](../../templates/universal/PROJECT_PROFILE.md)
- [Architecture Map](../../templates/universal/ARCHITECTURE_MAP.md)
- [Feature Template](../../templates/universal/FEATURE_TEMPLATE.md)
- [Release Readiness Checklist](../../templates/universal/RELEASE_CHECKLIST.md)
- [Environment Example](../../templates/universal/.env.example)
- [Git Ignore Template](../../templates/universal/.gitignore)

## Existing framework adapter notes

- [React](../../templates/react/README.md)
- [Vue](../../templates/vue/README.md)
- [Angular](../../templates/angular/README.md)

## Baseline preservation

The RFAB v1.0 package was previously created as a 14-file ZIP. Its documented inventory is recorded in [the v1.0 source inventory](V1.0_SOURCE_INVENTORY.md). The original ZIP contents are not currently available to this repository-writing session. Therefore, v1.0-R is a reconstruction, not an exact restoration.

If the original ZIP becomes available, compare it with the reconstructed documents and record differences. Do not silently overwrite either set of content.

## Change control

- Preserve accepted baseline documents.
- Identify the source and rationale for every substantive change.
- Label requirements, recommendations, examples, and unresolved decisions distinctly.
- Do not infer implementation authorization from documentation approval.
- Record accepted decisions and affected documents before revising the standard.
- Do not merge this workstream into main without explicit authorization.
