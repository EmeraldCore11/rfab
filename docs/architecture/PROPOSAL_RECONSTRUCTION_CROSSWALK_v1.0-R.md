# Proposal-to-Reconstruction Crosswalk — v1.0-R

**Status:** Working governance aid — draft  
**Purpose:** Distinguish themes present in the reconstructed standard from the separate, unapproved architecture refinement proposal.

> Similarity of subject matter or wording does not mean a proposal has been approved. The reconstructed standard remains a draft and is not an exact recovery of the missing original v1.0 package.

| Proposal | Proposal subject | Related reconstructed standard sections | Relationship in v1.0-R | Approval status |
|---|---|---|---|---|
| P-01 | Four conceptual architecture layers | §6.1 | Explicitly not adopted as a required four-layer model. The standard lists responsibility categories only. | Proposed; not approved |
| P-02 | Dependency direction and module boundaries | §§5.5, 6.2–6.4 | Similar principles appear as reconstructed guidance. The proposal's exact rules and scope have not been separately accepted. | Proposed; not approved |
| P-03 | Minimal, Standard, Advanced project profiles | §§2, 5.2, 6.2, 13 | The standard supports proportional complexity but does not define or adopt the three named profiles. | Proposed; not approved |
| P-04 | Security, reliability, accessibility expectations | §§5.7, 7.7, 8.1–8.4, 11 | These topics appear as broad reconstructed guidance. The proposal's specific wording and acceptance criteria remain undecided. | Proposed; not approved |
| P-05 | Layered testing and quality controls | §9 | The standard describes test levels and risk-based selection. This does not constitute separate approval of P-05. | Proposed; not approved |
| P-06 | ADRs and dependency register | §§10, 15; ADR template | The standard references important decisions and dependencies, but does not mandate a formal dependency register. | Proposed; not approved |
| P-07 | Separate standard, adapters, generator | §§12, 14 | The draft describes these as distinct responsibilities. The proposal's full governance and repository model remains unapproved. | Proposed; not approved |
| P-08 | Independent artifact versioning | §15 | The draft requires change identification but explicitly does not adopt independent artifact versioning as policy. | Proposed; not approved |

## Interpretation rules

1. The reconstructed standard was authored as a working draft from recorded project direction.
2. A topic's appearance in the draft does not change the status of the corresponding proposal.
3. Acceptance of the reconstructed standard would accept only the text and requirements explicitly contained in the accepted version.
4. Any decision to adopt, revise, or reject P-01 through P-08 must be recorded separately.
5. If a proposal is later accepted, identify the exact affected sections and issue a controlled revision rather than assuming the current draft already implements it.

## Review questions

- Are any reconstructed standard statements intended to be mandatory, or should they remain recommendations?
- Which proposal items should be adopted, revised, deferred, or rejected?
- Should a formal dependency register be required only for projects above a defined complexity threshold?
- What evidence should demonstrate that a project follows the accepted standard?
