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
- **Handoff:** `handoffs/<N>-<KEY>-T-NN.md` (fix round: `handoffs/<N>-<KEY>-T-NN-fix<r-1>.md`) · **Requirements:** <KEY>-REQ-NN …
- **Completion report commit:** <sha> (must equal the reviewed commit)
- **Previous round:** <link or "none">

## Summary for the PR comment
Posted first in the PR comment, with the full report below it.

> **Review r<r>** of #<N> (<KEY>-T-NN) at `<sha>` — **<STATUS>**
> Critical <n> · Major <n> · Minor <n> · Nit <n> · Gates: <pass / fail> · AC: <n>/<n> verified
> - R<r>-NN — <Severity> — <title> (`file:line`) (one line per Critical/Major; "none" if there are none)
> - Previous round: <n>/<n> items fixed (or "first round")

## 1. Overall status
**APPROVED / CHANGES REQUESTED / BLOCKED** — <one sentence why>

| Severity | Count |
|---|---|
| Critical | 0 |
| Major | 0 |
| Minor | 0 |
| Nit | 0 |

Status rules:
- **APPROVED:** 0 Critical and 0 Major, every acceptance criterion Yes, every gate passes vs baseline,
  every Critical/Major of the previous round fixed.
- **CHANGES REQUESTED:** at least one Critical or Major.
- **BLOCKED:** the review cannot be judged: the handoff Base is not the branch the work was cut from, the
  completion report commit is not the branch HEAD, a gate cannot run, or a requirement is missing or contradictory.
  Name what must be resolved.

## Previous round (round 2 and later — delete in round 1)

| Item | Severity | Fixed? | Evidence (file:line / commit) |
|---|---|---|---|
| R<r-1>-01 | Major | Yes / Partly / No | |

Changes beyond the fix items (`git diff <previous reviewed commit>..HEAD`): <none / list → scope creep, Major>

## 2. Requirement compliance

| REQ / acceptance criterion | Implementer claim | Verified? | Evidence (file:line or test) |
|---|---|---|---|
| <KEY>-REQ-NN/AC-N — <criterion> | Yes / Partly / No | Yes / Partly / No | |

A claim that does not hold is an issue in section 7.

Edge cases checked: <list>

### Error paths
Every row of the handoff's "Error paths".

| Error (api-mapping.md) | Handled as stated? | Tested? (test name) |
|---|---|---|

### Copy (UI tasks)
- Translation keys from the handoff present in every locale: <yes / missing: key, locale>
- No hardcoded user-facing strings; no hand edits to generated files: <yes / list>

### Design compliance (UI tasks)
Checked against the design-tool frame or `design/<screen>.html#<state>` named in the handoff and ui-ux-spec.md.

| Screen / state | Implemented? | Theme tokens used (no hardcoded colours, sizes, text styles) | Notes |
|---|---|---|---|
| <screen> / loading, empty, error, … | Yes / Partly / No | Yes / No | |

## 3. Architecture compliance
<Layer placement, dependency direction, DI, routing — each checked against AGENTS.md /
docs/project/architecture.md and the neighbouring feature. Cite the rule or reference file.>

## 4. Code quality
<Duplication, complexity, naming, reuse of existing components, unused code or dependencies,
leaks (subscriptions, controllers, streams, timers not disposed), performance.>

## 5. Testing

| Changed logic | Test | Scenarios covered | Missing |
|---|---|---|---|

Bug fix red-before: implementer claim <…> · reviewer: <verified by reverting the fix locally / not applicable / not verified — why>

## 6. Automated verification

| Gate (from AGENTS.md) | Baseline | Reported by implementer | Result (reviewer run) |
|---|---|---|---|
| <analyze> | <n> issues, 0 errors | | <n> issues (new: <n>), <n> errors |
| <tests> | <n> passed | | <n> passed, <n> failed |
| <other gate> | | | |

Scope check: files outside the handoff's "In scope" list: <none / list>

## 7. Issues
Severity per `docs/README.md` → Code review. Number issues `R<r>-NN`; fix handoffs and the next round cite these IDs.

### R<r>-01 — <Severity> — <short title>
- **Where:** `path/to/file.dart:123`
- **Covers:** <KEY>-REQ-NN/AC-N, or "none"
- **Problem:** <what is wrong, with evidence>
- **Why it matters:** <user / data / maintainability impact>
- **Standard:** <AGENTS.md line, docs/project section, or reference file — "none" for Minor/Nit opinions>
- **Fix:** <recommended solution>

## 8. Final recommendation
- **Must change before approval (Critical + Major):** <R<r>-NN …, or "none">
- **Optional (Minor + Nit):** <R<r>-NN …, or "none">
- **Fix handoff:** <`handoffs/<N>-<KEY>-T-NN-fix<r>.md` with the items above / not needed>
- **Pre-existing issues (not in this diff):** <list with file:line, no severity, do not affect the status;
  propose a separate issue for each, or "none">
