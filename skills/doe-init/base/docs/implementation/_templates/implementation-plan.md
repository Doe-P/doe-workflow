---
title: Implementation Plan — <Feature>
feature: <feature_slug>
key: <KEY>
doc_type: implementation-plan
status: Draft            # Draft | In Review | Approved | Superseded
owner: Claude Code
approver: <developer GitHub handle>
approved_in:             # PR link
updated: YYYY-MM-DD
related: []
---

# Implementation Plan — <Feature>

Questions raised while planning go to Open questions in requirements.md (`Blocks: G3` unless they can wait).

## 1. Scope
- In scope (REQ IDs):
- Out of scope:

## 2. Approach
<Phases in order; reference architecture sections.>

## 3. Sequencing & dependencies
| Phase | Tasks | Depends on (task / backend deploy / decision) |
|---|---|---|

## 4. Delivery risks & mitigation
Schedule, backend deploys, approvals, environments. Technical risks stay in architecture.md section 11.
| Risk | Impact | Mitigation |
|---|---|---|

## 5. Definition of done
- Every issue PR merged into `feature/impl-<feature-slug>`, and the feature PR into `{{BASE_BRANCH}}` approved at G4
- Every acceptance criterion verified (Testing Strategy section 4 and QA test cases)
- Quality gates in AGENTS.md pass
- Translations complete ({{LOCALE_CODES}}); docs updated in the same PRs

## Changelog
- YYYY-MM-DD — Draft created
