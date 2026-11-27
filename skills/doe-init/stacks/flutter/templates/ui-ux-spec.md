---
title: UI/UX Specification — <Feature>
feature: <feature_slug>
key: <KEY>
doc_type: ui-ux-spec
status: Draft            # Draft | In Review | Approved | Superseded
owner: Claude Code
approver: <developer GitHub handle>
approved_in:             # PR link
updated: YYYY-MM-DD
related: []
---

# UI/UX Specification — <Feature>

## Design source
- **Design tool:** {{DESIGN_TOOL}}, page/frame `<Feature page>` (or "none — follow existing screens")
- **Format:** designs live only in {{DESIGN_TOOL}} (created through its MCP). If it is unavailable, ask the developer
  before using the HTML fallback: one self-contained `design/<screen>.html` per screen, one section per state
  (`id="initial"`, `id="loading"`, …), colours and text styles from the theme mapping below.
  Never export PNG/JPG.
- **Design size:** {{SIZING}} · **Font:** {{FONT}}
- **Ready for dev:** frames (or HTML files) marked after G1 approval. If a design changes later, set this spec back to In Review.
- **Design step:** the screens and states below are created in the design tool during G1 ("UI design" in
  G1 steps, `docs/README.md`), after the User Flow and before this spec is filled in. Without a design tool,
  follow existing screens. No G2 work starts until G1 is approved.

## Screens
| Screen | Route path | Page file | Design (frame id or `design/<screen>.html`) | Reused widgets (`{{CORE_DIR}}`) | REQ |
|---|---|---|---|---|---|
| | | | | | |

## States per screen
| Screen | initial | loading | success | failure | empty | REQ |
|---|---|---|---|---|---|---|
| | <frame id or `<screen>.html#initial`> | | | | | |

`REQ` names the requirement or criterion (`<KEY>-REQ-NN/AC-N`) each non-default state comes from.
A state that no requirement asks for is an open question, not a silent addition.

## Design values → existing theme
Map every colour and text style to the existing theme (`{{THEME_FILE}}`).
A value with no match is an open question in requirements.md (`Blocks: G1` unless it can wait), never a new token.
| Design value | Used for | Theme mapping |
|---|---|---|

## Validation & messages
| Field | Rule | Message key |
|---|---|---|

## Copy (translations)
| Key | <one column per language: {{LANGUAGES}}> |
|---|---|

## Accessibility notes

## Changelog
- YYYY-MM-DD — Draft created
