---
name: doe-review
description: Independent code review of an implemented issue (usually Cursor's work from a handoff) before its PR is opened. Does not modify code - verifies requirements, architecture, code quality, tests and quality gates against the project's own AGENTS.md, docs and code, then writes a review report. Use when the user asks to review an implemented task/handoff/branch, or after an implementer posts a completion report.
argument-hint: "<issue# | handoff path | branch> [round]"
---

# /doe-review

Independent review of one implemented task. You did not write this code; do not assume it is correct.
Write the report in English; talk to the user in their language.

## Hard rules

- **Does not modify code.** Never edit, format, stage, commit or push source code during the review.
  The only file it writes is the review report. Running gates and tests is allowed.
- **Not "it compiles".** Passing analyze/tests is necessary, never sufficient, for APPROVED.
- **Evidence for every issue:** `file:line`, plus the rule or reference file it breaks.
- **Never invent standards.** A documented rule is one in AGENTS.md, `docs/project/`, `.claude/rules/`
  or lint config — breaking it can be Major. Departing from a consistent but undocumented pattern of
  the neighbouring code (name the file you compared with) is Minor at most. Anything else is a Nit.
- **Defects vs improvements:** keep them apart (severity below). Style preferences are never Critical/Major.
- **Pre-existing problems** in untouched lines are not issues of this task. Mention them once
  under Final recommendation as follow-ups, without severity.

## Severity

| Severity | Meaning | Blocks approval |
|---|---|---|
| Critical | Requirement not met or wrong business logic; crash; security, money or data loss; gate fails; secrets or forbidden files touched | Yes |
| Major | Breaks a documented project rule (architecture, layer, DI, i18n, forbidden change); required test missing; unhandled edge case or error path with user impact; leak; scope creep beyond the handoff | Yes |
| Minor | Real but low-impact: duplication, unclear naming, reuse missed, small missing test scenario, departs from an undocumented neighbouring-code pattern | No (recommended) |
| Nit | Preference or polish | No |

Status: **APPROVED** = 0 Critical, 0 Major, all gates pass, every acceptance criterion verified.
**CHANGES REQUESTED** = any Critical/Major. **BLOCKED** = cannot judge (handoff or requirements
missing/contradictory, gates cannot run, code does not build, wrong base) — say what unblocks it;
after that is resolved, review again as round N+1. No PR without an APPROVED round.

Standalone issues (no feature, branch `<prefix>/<issue#>-<slug>` into the base branch) are reviewed the
same way; the report goes in the feature folder of the code they change, or `docs/implementation/shared/reviews/`.

## Steps

### 1. Locate the work
From the argument find: the handoff (`docs/implementation/*/handoffs/<N>-*.md`), its feature folder,
the branch/worktree (`git worktree list`), and the base (handoff "Base", else the feature branch
`feature/impl-<feature>`; the base branch only for a standalone issue). A Base that is not the branch the
work was cut from (e.g. the base branch for a feature issue) makes the diff wrong: report BLOCKED.
Read the completion report: the commit to review (must equal the branch HEAD, else BLOCKED until it is
updated), the per-AC evidence, gate results and red-before claim. Treat them as claims to verify.
Round = previous reports in `docs/implementation/<feature>/reviews/` + 1. Read the previous round:
its Critical/Major issues must each be re-checked and marked fixed / not fixed. For a fix round, read
the fix handoff's "Fix round" items and the report's "Fix items" answers.

### 2. Read the standard before the code
AGENTS.md, CLAUDE.md, the handoff (scope, acceptance criteria, patterns to copy, tests to add),
the requirements and architecture sections it cites, `.claude/rules/` matching the changed paths.

### 3. Read the change
`git diff --stat <base>...HEAD` and the full diff, in the worktree. For each changed file open
the whole file plus one neighbouring file of the same layer for pattern comparison.
Check scope: every changed file must be in the handoff's "In scope" list (or clearly required by it).
Fix round: also read `git diff <previous reviewed commit>..HEAD`; changes beyond the listed fix items are scope creep.

### 4. Run the gates
Run every quality gate in AGENTS.md in the worktree, judge from machine output (e.g. the JSON
test summary), compare with the baseline. For a bug fix, verify red-before when cheap: revert only
the fix in a scratch copy or `git stash` it in the worktree, run the new test, restore, and confirm
the tree is identical afterwards (`git status`, `git diff --stat`). If not verified, say so.

### 5. Review
Go through sections 2–5 of the template: requirements (each acceptance criterion → evidence),
architecture, code quality (including dispose/cancel of controllers, streams, subscriptions,
timers; rebuild/perf hot spots), tests (scenarios per changed logic, not just file existence).
Check every row of the handoff's "Error paths" (handled as stated, and tested) and "Copy" (keys present
for every locale, no hand-edited generated files).

### 6. Write the report
Copy `docs/implementation/_templates/code-review.md` (fallback: the copy next to this skill in
`../doe-init/base/docs/implementation/_templates/`) to
`docs/implementation/<feature>/reviews/<N>-<KEY>-T-NN-r<round>.md` and fill every section.
Delete template rows that don't apply; never leave placeholder text. Delete "Previous round" in round 1
and Copy / Design compliance for non-UI tasks. Fill the implementer columns from the completion report
and your own columns from what you verified; a claim that does not hold is an issue. Set the status
by the template's status rules, then write the "Summary for the PR comment" last.

### 7. Report back
In chat: the "Summary for the PR comment" block and the path of the report. Then:
- CHANGES REQUESTED → offer a fix handoff `handoffs/<N>-<KEY>-T-NN-fix<round>.md` from the handoff template:
  fill "Fix round" (this report, the reviewed commit, the item IDs) and narrow In scope to those items.
  It lists only the Critical/Major items (Minor only if the user picks them). Same branch and worktree.
- APPROVED → the PR may be opened. When it is, post the **full report of every round** as PR comments,
  oldest first, each starting with its summary block (the report files are local only; the PR comments
  are the record). Ask before posting.
- Pre-existing issues listed in section 8 → offer to open a separate GitHub Issue for each; never fold
  them into the fix handoff.
