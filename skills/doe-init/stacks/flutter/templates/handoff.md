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

- **Issue:** #<N> · **Branch:** <feature|bugfix|refactor|chore>/<N>-<slug> · **Worktree:** ../{{PROJECT_NAME}}-<N>
- **Base:** origin/feature/impl-<feature_slug> (standalone issue outside a feature: origin/{{BASE_BRANCH}}).
  `/doe-review` diffs against this branch.
- **Depends on:** <task / PR that must be merged into the base first, or "none">
- **Read first:** AGENTS.md, requirements.md (<REQ IDs>), architecture.md §…, api-mapping.md, ui-ux-spec.md

## Setup (done by Claude with this handoff)
```sh
git fetch origin
git worktree add ../{{PROJECT_NAME}}-<N> -b <branch> origin/feature/impl-<feature_slug>
```
Work only in that worktree. This handoff stays in the main checkout (local only): read it from there.

## Fix round (fix handoffs only — delete otherwise)
- **Review report:** `reviews/<N>-<KEY>-T-NN-r<r>.md` · **Reviewed commit:** <sha>
- **Fix these items only:** R<r>-01, R<r>-02, … (Critical/Major; Minor only if listed here)
- Scope is limited to these items. In scope below lists only the files they need.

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

## Copy (UI tasks)
Translation keys to add in {{TRANSLATION_PATHS}} for every locale ({{LOCALE_CODES}}), from ui-ux-spec.md.
Do not hand-edit {{GENERATED_DIRS}}.

| Key | Used in |
|---|---|

## Acceptance criteria
- [ ] <KEY>-REQ-NN/AC-N — <criterion, copied from requirements.md>

## Error paths
Rows of the Errors table in api-mapping.md this task handles, with the tests from testing-strategy.md.

| Error (api-mapping.md) | Expected handling | Test |
|---|---|---|

## Tests to add
- [ ] test/…/<f>/… — <cases> (bug fix: must fail before the fix)

## Gates
Run every quality gate in AGENTS.md. Baseline for this task: analyze <n> issues / 0 errors · tests <n> passed
(at <sha>). Pass = 0 errors, no new analyzer issues, 0 failed tests.

## Stop and report when
Write it under "Blocked / questions" and stop. Do not guess.
- A change is needed outside In scope, or a new dependency, pubspec, native or CI change
- An acceptance criterion is ambiguous or contradicts the design or another document
- The design uses a colour, text style or widget with no match in the theme / `{{CORE_DIR}}`
- The API lacks a field or error the task needs, or behaves differently from api-spec.md
- The pattern to copy does not fit the task
- A gate fails for a reason outside this task

## Constraints
No new dependencies, no pubspec/native/CI changes, no secrets, no hand edits to generated code.
Stage files by path (no `git add -A/-u/.`, no `commit -a`). No amend, rebase or push.
Commit with `git commit -m "<subject>" -m "<body>"`.

---

## Completion report ({{IMPLEMENTER}} fills in)
> After this report Claude runs `/doe-review`. Don't open the PR yourself.
- **Commit to review:** <sha> (HEAD of the branch)
- **Summary:**
- **Files changed:**
- **Acceptance criteria:**

  | AC | Done? | Evidence (test or file:line) |
  |---|---|---|
  | <KEY>-REQ-NN/AC-N | Yes / Partly / No | |

- **Tests added:**
- **Red-before (bug fix):** <test failed before the fix: yes, how checked / not applicable>
- **Gate results:** <each AGENTS.md gate: analyze <n> issues / <n> errors · tests <n> passed, <n> failed>
- **Fix items (fix round):** <R<r>-NN → fixed in <file:line> / not fixed, why>
- **Deviations from handoff:**
- **Blocked / questions:**
