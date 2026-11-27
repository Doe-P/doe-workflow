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
Priority: **Must** = done before G4 · **Should** = may be deferred only with a recorded `<KEY>-D-NN`
decision · **Could** = done if time allows.

Include the error, empty and permission-denied outcomes the user sees as requirements, not only the
happy path. How each state looks belongs in ui-ux-spec.md.

| ID | Requirement | Priority |
|---|---|---|
| <KEY>-REQ-01 | | Must |

### <KEY>-REQ-01 — <short title>
- AC-1: Given … When … Then …
- AC-2: Given … When … Then …

Each acceptance criterion is referenced as `<KEY>-REQ-NN/AC-N` (tasks, handoffs, test cases, reviews).

## 5. Non-functional requirements
- Localization: all copy in {{LANGUAGES}}
- Environments affected: {{FLAVORS}}
- Platforms affected: {{PLATFORMS}}
- Security: authentication / authorization / sensitive data (state which apply, or "none")
- Feature flag / kill switch: <name and source, or "none">
- Offline / timeout / unknown-result behaviour:

## 6. Dependencies & constraints
<Backend APIs (link api-spec.md), other features, device permissions, release gates.>

## 7. Decisions
Feature scope and behaviour only. A technical decision that departs from `docs/project/` is an ADR.

| ID | Decision | Rationale | Decided by | Date |
|---|---|---|---|---|
| <KEY>-D-01 | | | Developer | |

## 8. Open questions
`Blocks` = the earliest gate that cannot be approved while the question is unanswered (G1 / G2 / G3 / —).

| ID | Question | For (Developer / Backend / Product) | Blocks | Asked (date, channel) | Answer (date, channel) |
|---|---|---|---|---|---|
| <KEY>-Q-01 | | | G1 | | |

## Changelog
- YYYY-MM-DD — Draft created
