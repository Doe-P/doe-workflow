---
title: Requirements — <Feature>
feature: <feature_slug>
key: <KEY>
doc_type: requirements
status: Draft            # Draft | In Review | Approved | Superseded
owner: Claude Code
approver: <developer GitHub handle>
approved_in:             # PR link
updated: YYYY-MM-DD
related: []
---

# Requirements — <Feature>

## 1. Background
<Problem, who is affected, source of the request (link to chat decision, issue, backend doc).>

## 2. Goals / Non-goals
- Goal:
- Non-goal:

## 3. Users & entry points
<User type, login state, where the feature starts (screen, menu, deep link, notification…).>

## 4. Functional requirements
| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| <KEY>-REQ-01 | | Must | Given … When … Then … |

## 5. Non-functional requirements
- Localization: all copy in {{LANGUAGES}}
- Environments affected: {{FLAVORS}}
- Security: authentication / authorization / sensitive data (state which apply, or "none")
- Feature flag / kill switch: <name and source, or "none">
- Offline / timeout / unknown-result behaviour:

## 6. Dependencies & constraints
<Backend APIs (link api-spec.md), other features, device permissions, release gates.>

## 7. Decisions
| ID | Decision | Decided by | Date |
|---|---|---|---|
| <KEY>-D-01 | | Developer | |

## 8. Open questions
| ID | Question | For (Developer / Backend / Product) | Asked (date, channel) | Answer |
|---|---|---|---|---|
| <KEY>-Q-01 | | | | |

## Changelog
- YYYY-MM-DD — Draft created
