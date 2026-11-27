# doe-workflow

Personal AI development workflow shared across projects: Claude Code researches, plans, documents and
reviews; Cursor implements approved GitHub Issues; the developer approves every gate; GitHub is the
source of truth for tasks and status.

| Path | What |
|---|---|
| `skills/doe-init/` | `/doe-init` — sets up a project: AGENTS.md, CLAUDE.md, CONTEXT.md, `docs/`, feature templates, `.claude/rules/`, `.cursor/rules/`, `.github/` PR + issue templates |
| `skills/doe-review/` | `/doe-review <issue#>` — read-only independent code review of an implemented issue before its PR; writes `reviews/<issue#>-<KEY>-T-NN-r<N>.md` |
| `skills/doe-init/base/` | Stack-independent process files (docs layout, gates, traceability, generic templates) |
| `skills/doe-init/stacks/<stack>/` | Stack layer. Only `flutter` exists now |

## Install (once per machine)

Requires [Claude Code](https://claude.com/claude-code) and, for the GitHub steps of the workflow, the
[GitHub CLI](https://cli.github.com/) (`gh auth login`).

```sh
git clone git@github.com:Doe-P/doe-workflow.git ~/Desktop/personal/doe-workflow
mkdir -p ~/.claude/skills
ln -s ~/Desktop/personal/doe-workflow/skills/doe-init ~/.claude/skills/doe-init
ln -s ~/Desktop/personal/doe-workflow/skills/doe-review ~/.claude/skills/doe-review
```

Use `https://github.com/Doe-P/doe-workflow.git` instead if you don't use SSH. Cloning somewhere else
works too; point the links at that folder.

Start a new Claude Code session to pick up newly linked skills. Edits in the clone take effect in every
project immediately. To update: `git -C ~/Desktop/personal/doe-workflow pull`.

Then, in a Flutter project: run `/doe-init`, review the generated files, and commit them on a branch.

## Gates G1–G4

Each feature passes four gates in order. Work on a gate starts only after the previous gate is approved,
and no gate is approved while an open question that blocks it is unanswered. The full rules are in the
generated `docs/README.md` (source: `skills/doe-init/base/docs/README.md.tmpl`).

| Gate | Documents | Approved by | Unblocks |
|---|---|---|---|
| **G1** — what to build | Requirements (REQ + acceptance criteria `<KEY>-REQ-NN/AC-N`), API Spec, User Flow, UI design, UI/UX Spec, feature KEY | Developer | Architecture |
| **G2** — how to build it | Architecture (incl. non-functional design), API Mapping (incl. error mapping), ADRs | Developer | Planning |
| **G3** — the plan | Implementation Plan, Task Breakdown, Testing Strategy, QA Test Cases | Developer (QA agreement relayed by the developer) | Creating GitHub Issues |
| **G4** — ship | Feature branch → base branch PR, Test Results, 3–4 screenshots | Reviewers the developer picks; a human merges | Merge |

- **G1:** UI design is made in the design tool (FigCraft, through its MCP). The HTML fallback is used only
  after the developer agrees, and designs are never exported as PNG/JPG. G1 is always approved on its own.
- **G2:** a technical decision that departs from `docs/project/` needs an ADR; ADRs become `Accepted` at G2.
- **G3:** every **Must** acceptance criterion needs a task and a test. L-sized tasks are split.
  G2 and G3 may share one docs PR for small features.
- **Between G3 and G4:** one Issue = one branch = one handoff = one PR into the feature branch. Cursor
  implements, `/doe-review` must be APPROVED before the PR opens, and the developer merges.
- **G4:** sync the base branch into the feature branch, QA tests the shared test cases (Google Sheet, on
  the developer's request), defects go through the same issue → review → PR flow and are re-tested, and the
  test results verdict must be **Ready for merge**.

Docs PRs (G1–G3) need only the developer's approval. Code into the base branch (G4) needs reviewer approval.

## Rules

- Templates use `{{VAR}}` placeholders. Variables and how to detect them: `skills/doe-init/reference/variables.md`.
- Never put project-specific values here. Project facts live in each project's AGENTS.md / docs.
- To add a stack: copy `stacks/flutter/`, then adjust `AGENTS.md.tmpl`, `docs/project/`, `templates/`, `rules/`.
