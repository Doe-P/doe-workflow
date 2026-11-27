---
title: Architecture — <Feature>
feature: <feature_slug>
key: <KEY>
doc_type: architecture
status: Draft            # Draft | In Review | Approved | Superseded
owner: Claude Code
approver: <developer GitHub handle>
approved_in:             # PR link
updated: YYYY-MM-DD
related: []
---

# Architecture — <Feature>

Follows `docs/project/architecture.md`. Anything that departs from it needs an ADR.
Questions raised while designing go to Open questions in requirements.md (`Blocks: G2` unless they can wait).

## 1. Context
<How this feature fits the app. Link REQ IDs.>

## 2. Affected code
| Layer | File | New / Changed | Purpose | REQ |
|---|---|---|---|---|
<!-- One row per layer folder the project uses (see docs/project/architecture.md). -->
| | {{FEATURES_DIR}}<f>/… | | | |
| core (di / router / constants / widgets) | | | | |

## 3. Data flow
<Data flow from docs/project/architecture.md.> Results: {{RESULT_TYPE}}. <Describe what this feature adds at each step.>

## 4. State
<State holder name and fields; follow the pattern of the neighbouring feature ({{STATE_PATTERN}}).>
| Field | Type | Purpose |
|---|---|---|

## 5. Dependency injection
<Registrations added in `{{DI_PATH}}`.>

## 6. Routing
| Path constant (`{{ROUTE_PATHS_FILE}}`) | Page | Arguments |
|---|---|---|

## 7. Translations
Keys go in {{TRANSLATION_PATHS}} ({{LOCALE_CODES}}). List them in ui-ux-spec.md.
Do not hand-edit {{GENERATED_DIRS}}.

## 8. Reuse
<Existing widgets, helpers, policies reused, with paths.>

## 9. New dependencies / patterns
None. (If any → ADR required: link)

## 10. Non-functional design
How each item in requirements.md section 5 is met. Write "n/a" with the reason when it does not apply.
- Security (auth, authorization, sensitive data storage and logging):
- Feature flag / kill switch (where it is read, what is hidden when off):
- Offline / timeout / unknown result (detection, retry, what the user sees; error paths in api-mapping.md):
- Environments / platforms (differences per flavor or platform):

## 11. Risks & trade-offs

## Changelog
- YYYY-MM-DD — Draft created
