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
- **Design size:** {{SIZING}} · **Font:** {{FONT}}
- **Ready for dev:** frames marked after G1 approval. If a frame changes later, set this spec back to In Review.

## Screens
| Screen | Route path | Page file | Frame id | Export | Reused widgets (`{{CORE_DIR}}`) |
|---|---|---|---|---|---|
| | | | | `design/<screen>.png` | |

## States per screen
| Screen | initial | loading | success | failure | empty |
|---|---|---|---|---|---|
| | `design/<screen>-initial.png` | | | | |

## Design values → existing theme
Map every colour and text style to the existing theme (`{{THEME_FILE}}`).
A value with no match is an open question, never a new token.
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
