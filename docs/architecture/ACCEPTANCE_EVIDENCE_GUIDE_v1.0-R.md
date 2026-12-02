# RFAB Standard Acceptance Evidence Guide — v1.0-R

**Status:** Reconstructed guidance — draft for review  
**Purpose:** Give reviewers practical evidence prompts for evaluating adoption of the universal standard without imposing a universal folder structure or toolchain.

> This guide is not a certification scheme. Evidence should be proportionate to application size, risk, and complexity. The reconstructed standard itself is not yet approved.

| Standard area | Evidence that may demonstrate adoption | Reviewer questions |
|---|---|---|
| Project purpose and scope | Completed project profile or equivalent project brief | Are users, goals, constraints, and non-goals clear? |
| Architecture organization | Architecture map, module inventory, or equivalent diagram | Can maintainers identify feature responsibilities and important boundaries? |
| Dependencies | Dependency map, module rules, or documented exceptions | Are dependency directions understandable? Are cycles or hidden cross-feature dependencies present? |
| Components and presentation | Representative feature/component design and code review | Are responsibilities clear? Are complex workflows separated where useful? |
| State ownership | State inventory or architecture map entries | Is the source of truth for important state known? Are persistence and invalidation behaviors clear? |
| Routing and authorization | Route design and server-side authorization contract | Are client route checks incorrectly treated as security enforcement? |
| API and data access | API boundary documentation, runtime validation, and error-handling tests | Are external responses treated as untrusted? Are failure and retry semantics understood? |
| Configuration | Environment-variable inventory and inspection of built client artifacts | Are secrets absent from source and browser-delivered bundles? |
| Error and recovery behavior | Critical journey tests or documented manual test results | Are important loading, empty, failure, and recovery states usable? |
| Security and privacy | Threat/risk notes, data inventory, dependency review, and relevant tests | Are trust boundaries, sensitive data, and privileged operations handled appropriately? |
| Accessibility | Documented target, automated results, manual keyboard/focus checks, and assistive-technology review as appropriate | Are key journeys usable without relying only on automated checks? |
| Performance | Measurements for representative user journeys | Are performance expectations defined and material bottlenecks understood? |
| Testing | Risk-based test plan and results | Are critical behaviors and integration boundaries covered meaningfully? |
| Documentation | Setup instructions, architecture map, ADRs, and release notes | Does documentation match the implementation and remain maintainable? |
| Release readiness | Completed release checklist and release record | Are outstanding risks, approvals, and rollback/recovery needs explicit? |

## Evidence quality

Good evidence is:

- Relevant to an actual project behavior or architecture decision.
- Current enough to reflect the implementation being reviewed.
- Specific about what was checked and what was not checked.
- Traceable to a test, document, review, or artifact.
- Honest about limitations and accepted risks.

A screenshot, checklist tick, generated folder, or passing build alone is not sufficient evidence for every architecture or quality claim.

## Proportionality

A small application may demonstrate several areas in one concise architecture note and a small test suite. A large application may need separate module maps, automated boundary checks, threat analysis, accessibility testing, and release evidence.

The objective is meaningful verification, not paperwork volume.
