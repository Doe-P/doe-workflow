# doe-workflow

Personal AI development workflow shared across projects (local only).

| Path | What |
|---|---|
| `skills/doe-init/` | `/doe-init` — sets up a project: AGENTS.md, CLAUDE.md, CONTEXT.md, `docs/`, feature templates, `.claude/rules/`, `.cursor/rules/`, `.github/` PR + issue templates |
| `skills/doe-review/` | `/doe-review <issue#>` — read-only independent code review of an implemented issue before its PR; writes `reviews/<issue#>-<KEY>-T-NN-r<N>.md` |
| `skills/doe-init/base/` | Stack-independent process files (docs layout, gates, traceability, generic templates) |
| `skills/doe-init/stacks/<stack>/` | Stack layer. Only `flutter` exists now |

## Install (once per machine)

```sh
ln -s ~/Desktop/personal/doe-workflow/skills/doe-init ~/.claude/skills/doe-init
ln -s ~/Desktop/personal/doe-workflow/skills/doe-review ~/.claude/skills/doe-review
```

Edits in this folder take effect in every project immediately (start a new Claude Code session
to pick up a newly linked skill).

## Rules

- Templates use `{{VAR}}` placeholders. Variables and how to detect them: `skills/doe-init/reference/variables.md`.
- Never put project-specific values here. Project facts live in each project's AGENTS.md / docs.
- To add a stack: copy `stacks/flutter/`, then adjust `AGENTS.md.tmpl`, `docs/project/`, `templates/`, `rules/`.
