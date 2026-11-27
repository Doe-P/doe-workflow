---
title: Handoff — <KEY>-T-NN — Issue #<N>
feature: <feature_slug>
key: <KEY>
doc_type: handoff
owner: Claude Code
updated: YYYY-MM-DD
related: [#<N>, <KEY>-T-NN, <KEY>-REQ-NN]
---

# Handoff — <KEY>-T-NN — Issue #<N>

- **Issue:** #<N> · **Branch:** <feature|bugfix|refactor|chore>/<N>-<slug> · **Worktree:** ../{{PROJECT_NAME}}-<N> · **Base:** origin/{{BASE_BRANCH}}
- **Read first:** AGENTS.md, requirements.md (<REQ IDs>), architecture.md §…, api-mapping.md, ui-ux-spec.md

## Goal
<One or two sentences.>

## In scope
| File | Action |
|---|---|

## Out of scope
<Explicit list. Anything else → stop and report.>

## Patterns to copy
- <path to reference file> — <what to copy from it>

## Design (UI tasks)
- {{DESIGN_TOOL}} frame id, or `design/<screen>.html#<state>` for the HTML fallback, from ui-ux-spec.md (states, tokens, copy). No image exports.

## Acceptance criteria
- [ ] <KEY>-REQ-NN/AC-N — <criterion, copied from requirements.md>

## Tests to add
- [ ] test/…/<f>/… — <cases> (bug fix: must fail before the fix)

## Gates
`flutter analyze`: 0 errors, no new issues vs the baseline in AGENTS.md · `flutter test --reporter json`: all pass

## Constraints
No new dependencies, no pubspec/native/CI changes, no secrets, no hand edits to generated code.
Stage files by path (no `git add -A/-u/.`, no `commit -a`). No amend, rebase or push.
Commit with `git commit -m "<subject>" -m "<body>"`.

---

## Completion report ({{IMPLEMENTER}} fills in)
> After this report Claude runs `/doe-review`. Don't open the PR yourself.
- **Summary:**
- **Files changed:**
- **Tests added:**
- **Gate results:** analyze <n> issues / <n> errors · tests <n> passed
- **Deviations from handoff:**
- **Blocked / questions:**
