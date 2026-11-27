---
title: Code Review — <KEY>-T-NN — Issue #<N> — Round <r>
feature: <feature_slug>
key: <KEY>
doc_type: code-review
owner: Claude Code
updated: YYYY-MM-DD
related: [#<N>, <KEY>-T-NN, <KEY>-REQ-NN, handoffs/<N>-<KEY>-T-NN.md]
---

# Code Review — <KEY>-T-NN — Issue #<N> — Round <r>

- **Branch:** · **Base:** · **Reviewed commit:** <sha> · **Diff:** <n> files, +<a> / −<d>
- **Handoff:** `handoffs/<N>-<KEY>-T-NN.md` · **Requirements:** <KEY>-REQ-NN …
- **Previous round:** <link or "none">

## 1. Overall status
**APPROVED / CHANGES REQUESTED / BLOCKED** — <one sentence why>

| Severity | Count |
|---|---|
| Critical | 0 |
| Major | 0 |
| Minor | 0 |
| Nit | 0 |

## 2. Requirement compliance
| REQ / acceptance criterion | Implemented? | Evidence (file:line or test) |
|---|---|---|
| <KEY>-REQ-NN/AC-N — <criterion> | Yes / Partly / No | |

Edge cases and error handling checked: <list>

## 3. Architecture compliance
<Layer placement, dependency direction, DI, routing — each checked against AGENTS.md /
docs/project/architecture.md and the neighbouring feature. Cite the rule or reference file.>

## 4. Code quality
<Duplication, complexity, naming, reuse of existing components, unused code or dependencies,
leaks (subscriptions, controllers, streams, timers not disposed), performance.>

## 5. Testing
| Changed logic | Test | Scenarios covered | Missing |
|---|---|---|---|

Bug fix red-before: <verified by reverting the fix locally / not applicable / not verified — why>

## 6. Automated verification
| Gate (from AGENTS.md) | Baseline | Result |
|---|---|---|
| <analyze> | <n> issues, 0 errors | <n> issues (new: <n>), <n> errors |
| <tests> | <n> passed | <n> passed, <n> failed |
| <other gate> | | |

Scope check: files outside the handoff's "In scope" list: <none / list>

## 7. Issues
### R<r>-01 — <Severity> — <short title>
- **Where:** `path/to/file.dart:123`
- **Problem:** <what is wrong, with evidence>
- **Why it matters:** <user / data / maintainability impact>
- **Standard:** <AGENTS.md line, docs/project section, or reference file — "none" for Minor/Nit opinions>
- **Fix:** <recommended solution>

## 8. Final recommendation
<What must change before approval (Critical + Major), what is optional (Minor + Nit),
and whether a fix handoff is needed: `handoffs/<N>-<KEY>-T-NN-fix<r>.md`.>
