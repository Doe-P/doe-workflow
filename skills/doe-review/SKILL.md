---
name: doe-review
description: Independent code review of an implemented issue (usually Cursor's work from a handoff) before its PR is opened. Read-only - verifies requirements, architecture, code quality, tests and quality gates against the project's own AGENTS.md, docs and code, then writes a review report. Use when the user asks to review an implemented task/handoff/branch, or after an implementer posts a completion report.
argument-hint: "<issue# | handoff path | branch> [round]"
---

# /doe-review

Independent review of one implemented task. You did not write this code; do not assume it is correct.
Write the report in English; talk to the user in their language.

## Hard rules

- **Read-only.** Never edit, format, stage, commit or push source code during the review.
  Allowed writes: the review report file only. Running gates and tests is allowed.
- **Not "it compiles".** Passing analyze/tests is necessary, never sufficient, for APPROVED.
- **Evidence for every issue:** `file:line`, plus the rule or reference file it breaks.
- **Never invent standards.** A standard exists only if it is in AGENTS.md, `docs/project/`,
  `.claude/rules/`, lint config, or is the consistent pattern of the neighbouring code
  (name the file you compared with). Otherwise it is an opinion → Minor or Nit at most.
- **Defects vs improvements:** keep them apart (severity below). Style preferences are never Critical/Major.
- **Pre-existing problems** in untouched lines are not issues of this task. Mention them once
  under Final recommendation as follow-ups, without severity.

## Severity

| Severity | Meaning | Blocks approval |
|---|---|---|
| Critical | Requirement not met or wrong business logic; crash; security, money or data loss; gate fails; secrets or forbidden files touched | Yes |
| Major | Breaks a documented project rule (architecture, layer, DI, i18n, forbidden change); required test missing; unhandled edge case or error path with user impact; leak; scope creep beyond the handoff | Yes |
| Minor | Real but low-impact: duplication, unclear naming, reuse missed, small missing test scenario | No (recommended) |
| Nit | Preference or polish | No |

Status: **APPROVED** = 0 Critical, 0 Major, all gates pass, every acceptance criterion verified.
**CHANGES REQUESTED** = any Critical/Major. **BLOCKED** = cannot judge (handoff or requirements
missing/contradictory, gates cannot run, code does not build, wrong base) — say what unblocks it.

## Steps

### 1. Locate the work
From the argument find: the handoff (`docs/implementation/*/handoffs/<N>-*.md`), its feature folder,
the branch/worktree (`git worktree list`), and the base (handoff "Base", else the feature branch).
Round = previous reports in `docs/implementation/<feature>/reviews/` + 1. Read the previous round:
its Critical/Major issues must each be re-checked and marked fixed / not fixed.

### 2. Read the standard before the code
AGENTS.md, CLAUDE.md, the handoff (scope, acceptance criteria, patterns to copy, tests to add),
the requirements and architecture sections it cites, `.claude/rules/` matching the changed paths.

### 3. Read the change
`git diff --stat <base>...HEAD` and the full diff, in the worktree. For each changed file open
the whole file plus one neighbouring file of the same layer for pattern comparison.
Check scope: every changed file must be in the handoff's "In scope" list (or clearly required by it).

### 4. Run the gates
Run every quality gate in AGENTS.md in the worktree, judge from machine output (e.g. the JSON
test summary), compare with the baseline. For a bug fix, verify red-before when cheap: revert only
the fix in a scratch copy or `git stash` it in the worktree, run the new test, restore, and confirm
the tree is identical afterwards (`git status`, `git diff --stat`). If not verified, say so.

### 5. Review
Go through sections 2–5 of the template: requirements (each acceptance criterion → evidence),
architecture, code quality (including dispose/cancel of controllers, streams, subscriptions,
timers; rebuild/perf hot spots), tests (scenarios per changed logic, not just file existence).

### 6. Write the report
Copy `docs/implementation/_templates/code-review.md` (fallback: the copy next to this skill in
`../doe-init/base/docs/implementation/_templates/`) to
`docs/implementation/<feature>/reviews/<N>-<KEY>-T-NN-r<round>.md` and fill every section.
Delete template rows that don't apply; never leave placeholder text.

### 7. Report back
In chat: status, the severity counts, every Critical/Major (one line each with file:line), path of
the report. Then:
- CHANGES REQUESTED → offer a fix handoff `handoffs/<N>-<KEY>-T-NN-fix<round>.md` listing only the
  Critical/Major items (Minor only if the user picks them).
- APPROVED → the PR may be opened; when it is, post a summary of the report as a PR comment
  (status, counts, gates, link to nothing local — paste the summary, the report file is local only).
  Ask before posting.
