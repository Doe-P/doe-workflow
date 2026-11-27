---
title: Test Results — <Feature> — <PR #<N> | QA round <N>>
feature: <feature_slug>
key: <KEY>
doc_type: test-results
owner: Claude Code
updated: YYYY-MM-DD
related: [#<issue>, PR #<N>]
---

# Test Results — <Feature> — <PR #<N> | QA round <N>>

- **Commit:** <sha> · **Branch:** · **Env:** {{FLAVORS}} · **Date:** · **Tester:**
- **File name:** `<YYYY-MM-DD>-pr<N>.md` for a PR, `<YYYY-MM-DD>-qa-r<N>.md` for a QA round on the feature
  branch before its PR exists.

## Automated
| Check | Baseline (<sha>) | Result |
|---|---|---|
| Static analysis | <n> issues, 0 errors | <n> issues (new: <n>), <n> errors |
| Tests | <n> passed | <n> passed, <n> failed |

## Manual
Source: <Google Sheet link shared with QA>, made from commit <sha>.

| TC | Covers | Priority | Result | Device / OS | Notes / evidence |
|---|---|---|---|---|---|
| <KEY>-TC-01 | <KEY>-REQ-01/AC-1 | Must | Pass / Fail / Blocked | | |

## Defects
Severity uses the code review scale (Critical / Major / Minor / Nit, `docs/README.md` → Code review).

| Issue | TC | Severity | Status (open / fixed in <sha> / accepted by developer: <link>) | Re-tested |
|---|---|---|---|---|

## Re-test after new commits
Commits added after the tested commit (bug fixes, merges from `{{BASE_BRANCH}}`) and the test cases re-run for them.

| Commit | Change | TCs re-run | Result |
|---|---|---|---|

## Verdict
**Ready for merge** only when all of these hold, otherwise **Not ready** with the reason:
- Automated: 0 errors, 0 failed tests, no new analyzer issues vs baseline, at the PR's head commit
- Every test case that covers a **Must** criterion is Pass
- Every Fail or Blocked has a defect issue that is fixed and re-tested, or accepted in writing by the developer
- No commit after the tested commit is left un-re-tested

Ready for merge / Not ready — <reason>
