---
name: doe-init
description: Initialize a project for the doe AI workflow - scans the codebase, asks what it cannot detect, then generates AGENTS.md, CLAUDE.md, CONTEXT.md, docs/ (project reference, process README, feature templates, ADR template) and local-only .claude/rules + .cursor/rules. Run only when the user types /doe-init.
disable-model-invocation: true
argument-hint: "[target dir, default: current project] [--stack flutter] [--dry-run]"
---

# /doe-init

Set up the current project (or the directory in the arguments) for the doe AI workflow.
Skill files live next to this SKILL.md (`base/`, `stacks/<stack>/`, `reference/`).
Write every question and the final report in the user's language. Generated files are in English.

## Hard rules

- **Never overwrite.** If a target file exists, do not write it. Collect it, and at the end show a
  short diff summary of what the template would add, then ask whether to merge. Merge only on a yes.
- **Never invent facts.** Every `{{VAR}}` comes from the scan or the user. If neither gives a
  value, write `TODO(doe-init): <what is missing>` in its place.
- **Never read secrets.** Detect `.env*`, `*.jks`, `*.keystore`, `keystore.properties`,
  `key.properties`, `google-services.json`, `GoogleService-Info.plist`, `shorebird.yaml`,
  `*.p12`, `*.p8`, `*.mobileprovision` by **file name only** (`find -name`). Never open them.
  List them under Forbidden in AGENTS.md.
- **Don't assume the stack beyond what `pubspec.yaml` proves.** A section marked
  `<!-- doe:requires <package> -->` is kept only when that package is a dependency; otherwise
  drop the section, or replace it with a TODO if the topic still matters (for example state management).
- **Follow the code as it is.** Describe the folders and patterns the project already uses,
  including odd spellings. Do not "fix" names in generated docs.
- **Local-only files** go in the repo's exclude file, never `.gitignore` (see step 6).
- **Markers** (remove every marker comment from the output; a comment left in a table breaks it):
  - `<!-- doe:requires <package> -->` applies to the **next line only**: keep that line if the package is
    a dependency, else drop it.
  - `<!-- doe:design-tool -->` applies to the **next line only**: keep it if `DESIGN_TOOL` is not none.
  - Other `<!-- … -->` comments are instructions to you: follow them, then delete them.
- **Check prescriptive rules against the code.** Every "must / never / don't" bullet in AGENTS.md
  and the rules files is a candidate, not a fact. Check it against the sampled files:
  followed everywhere → keep; violated in places → rephrase as "don't add new ones";
  contradicted everywhere → drop it.
- Don't commit, branch or push. The user reviews and commits.

## Steps

### 1. Preflight
1. Resolve the target dir. It must be a git repo (`git rev-parse --show-toplevel`). If not, stop and ask.
2. Detect the stack. `pubspec.yaml` with a `flutter:` SDK dependency → `flutter`. Anything else → stop:
   "Only the flutter stack exists in doe-workflow for now."
3. List which target files already exist (the file list in step 5). Tell the user in one line.
4. `--dry-run`: run steps 2–3 and print the plan (files + variables), write nothing.

### 2. Scan
Fill the variables in `reference/variables.md`. Read only: `pubspec.yaml`, `analysis_options.yaml`,
`README.md`, `lib/` tree (`find lib -maxdepth 3 -type d`), `lib/main*.dart` / `lib/main/`, `test/` tree,
`.github/workflows/` file names, `git branch -r`, `git log -1 --format=%h`, and a few representative
source files per layer (one datasource, one repository, one use case, one cubit/bloc/provider, the DI
setup, the router). Read the files; don't guess patterns from names.

### 3. Ask
Use AskUserQuestion (max 4 questions per call, at most 2 calls) for values the scan cannot give,
typically: product one-liner + users, UI languages, base branch + branch model, reviewers
(GitHub handles), design tool. Offer the detected value as the first option where there is one.

### 4. Baseline (optional)
Ask: "Run `flutter analyze` and `flutter test --reporter json` now to record a baseline? (takes minutes)".
On yes run both, record `ANALYZE_BASELINE` (issues, errors), `TEST_BASELINE` (passed count from the
JSON `done`/`testDone` events, not the last log line) and `BASELINE_SHA`. On no, write TODO.

### 5. Render and write
Render `{{VAR}}`, apply `doe:requires` markers, delete the marker comments, then write:

| Source | Target | Tracked by git? |
|---|---|---|
| `stacks/flutter/AGENTS.md.tmpl` | `AGENTS.md` | yes (user commits) |
| `base/CLAUDE.md.tmpl` | `CLAUDE.md` | yes |
| `base/CONTEXT.md.tmpl` | `CONTEXT.md` | yes |
| `base/docs/README.md.tmpl` | `docs/README.md` | yes |
| `stacks/flutter/docs/project/*.md.tmpl` | `docs/project/*.md` | yes |
| `stacks/flutter/.github/pull_request_template.md.tmpl` | `.github/pull_request_template.md` | yes |
| `base/.github/ISSUE_TEMPLATE/*.yml.tmpl` | `.github/ISSUE_TEMPLATE/*.yml` | yes |
| `base/docs/implementation/_templates/*` + `stacks/flutter/templates/*` | `docs/implementation/_templates/` | local only |
| `base/docs/decisions/adr/0000-template.md` | `docs/decisions/adr/0000-template.md` | local only |
| `stacks/flutter/rules/<topic>.md.tmpl` | `.claude/rules/<topic>.md` **and** `.cursor/rules/<topic>.mdc` | local only |

Rules for rendering:
- Stack templates override base templates with the same file name.
- Each rule template has one source with `description` + `globs` front matter. Render it twice:
  - Claude (`.claude/rules/<topic>.md`): front matter `paths:` as a YAML list of the globs, then the body.
  - Cursor (`.cursor/rules/<topic>.mdc`): front matter `description: <text>`, `globs: <comma-separated>`,
    `alwaysApply: false`, then the same body.
- Drop a rule whose topic does not exist in the project (e.g. no translations → no `translations`
  rule; no `domain/` folders → no `domain-layer` rule). Point globs at the project's real paths.
- Rules files carry only path-scoped extras. They must not repeat AGENTS.md (one fact, one place):
  Claude gets AGENTS.md through `@AGENTS.md` in CLAUDE.md; Cursor reads root AGENTS.md itself.
- `docs/project/*.md` describe the code as it is now, from the scan. Keep them short.

- `.github/` templates: skip a file when the repo already has a PR template (any of
  `.github/pull_request_template.md`, `.github/PULL_REQUEST_TEMPLATE/`, `docs/pull_request_template.md`)
  or an issue form with the same name. The `.yml` files must stay valid YAML after rendering.

### 6. GitHub labels
The issue templates use labels `bug`, `enhancement`, `type:task`, `status:needs-approval`, `status:ready`.
If `gh` is authenticated and the repo has a GitHub remote, list the missing ones (`gh label list`) and
ask before creating them (`gh label create`). Creating labels changes the remote repo; never do it unasked.

### 7. Local-only excludes
Resolve the exclude file with `git rev-parse --git-path info/exclude` (works in worktrees, where
`.git` is a file). Append the missing lines (check first; re-runs must not duplicate) under a
`# doe-workflow (local only)` header:
```
.claude/rules/
.cursor/rules/
docs/implementation/_templates/
docs/implementation/*/handoffs/
docs/implementation/*/reviews/
docs/decisions/adr/0000-template.md
```
Skip a line when `git check-ignore -q <path>` says it is already ignored.

### 8. Report
- Files written, files skipped (existed), excludes added.
- Every remaining `TODO(doe-init)` with file:line (`grep -rn "TODO(doe-init)"`).
- Next steps: review AGENTS.md, fill CONTEXT.md terms, commit the tracked files on a branch.
