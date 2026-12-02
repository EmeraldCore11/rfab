# RFAB Architecture Documentation

**Workstream:** Architecture documentation  
**Branch:** `Architecture-documentation`  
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
| React, Vue, Angular adapter notes | Initial draft | Guidance only; not validated starter templates |
| Architecture review v1.0-R | Findings recorded | Review only; does not approve the standard |
| Proposal-to-reconstruction crosswalk | Working governance aid | Clarifies proposal status; does not approve proposals |
| Acceptance evidence guide | Draft for review | Review aid; not a certification scheme |
| Architecture refinement proposal | Proposed | Discussion only; not approved |
| Decision record template | Working template | Process aid; does not approve decisions |

## Start here

1. Read the [Reconstruction Notice](RECONSTRUCTION_NOTICE.md).
2. Review the [Universal Architecture Standard v1.0-R](ARCHITECTURE_STANDARD_v1.0-R.md).
3. Read the [Architecture Review](../reviews/ARCHITECTURE_REVIEW_v1.0-R.md) before planning generator work.
4. Use the [Project Setup Guide](../PROJECT_SETUP_GUIDE.md) for a new application.
5. Review the [Technology Adapter Guide](../TECHNOLOGY_ADAPTERS.md) and the framework-specific notes.
6. Use the universal templates to document each application.

## Supporting documents

- [v1.0 source inventory](V1.0_SOURCE_INVENTORY.md) — known original package manifest; not a substitute for original contents.
- [Decision Record Template](DECISION_RECORD_TEMPLATE.md) — record consequential architecture choices.
- [Proposal-to-Reconstruction Crosswalk](PROPOSAL_RECONSTRUCTION_CROSSWALK_v1.0-R.md) — distinguishes reconstructed guidance from unapproved proposal items.
- [Acceptance Evidence Guide](ACCEPTANCE_EVIDENCE_GUIDE_v1.0-R.md) — evidence prompts for reviewing architecture adoption.
- [Architecture Refinement Proposal](../proposals/ARCHITECTURE_REFINEMENTS_PROPOSAL.md) — P-01 through P-08 remain unapproved proposals.

## Universal templates

- [Project Profile](../../templates/universal/PROJECT_PROFILE.md)
- [Architecture Map](../../templates/universal/ARCHITECTURE_MAP.md)
- [Feature Template](../../templates/universal/FEATURE_TEMPLATE.md)
- [Release Readiness Checklist](../../templates/universal/RELEASE_CHECKLIST.md)
- [Environment Example](../../templates/universal/.env.example)
- [Git Ignore Template](../../templates/universal/.gitignore)

## Framework adapter notes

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
- Do not merge this workstream into `main` without explicit authorization.
