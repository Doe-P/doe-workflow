---
title: API Mapping — <Feature>
feature: <feature_slug>
key: <KEY>
doc_type: api-mapping
status: Draft            # Draft | In Review | Approved | Superseded
owner: Claude Code
approver: <developer GitHub handle>
approved_in:             # PR link
updated: YYYY-MM-DD
related: []
---

# API Mapping — <Feature>

## Request: Params → body model → JSON
| Params field (domain/params) | Model field (data/models) | JSON key | Conversion |
|---|---|---|---|
| | | | e.g. double → JSON number |

## Response: JSON → model → entity
| JSON key | Model field | Entity field | Type / conversion | Null handling |
|---|---|---|---|---|

## Files
- Datasource: `{{FEATURES_DIR}}<f>/…`
- Model: `{{FEATURES_DIR}}<f>/…`
- Mapper (if the feature uses mappers): `{{FEATURES_DIR}}<f>/…`
- Entity: `{{FEATURES_DIR}}<f>/…`

## Changelog
- YYYY-MM-DD — Draft created
