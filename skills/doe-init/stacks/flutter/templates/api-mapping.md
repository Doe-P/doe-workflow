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

Questions raised while mapping go to Open questions in requirements.md (`Blocks: G2` unless they can wait).

## Request: Params → body model → JSON
| Params field (domain/params) | Model field (data/models) | JSON key | Conversion |
|---|---|---|---|
| | | | e.g. double → JSON number |

## Response: JSON → model → entity
| JSON key | Model field | Entity field | Type / conversion | Null handling |
|---|---|---|---|---|

## Errors: API → app → user
One row per error in api-spec.md, plus network loss, timeout and unparsable response.
Use the project's existing error types ({{RESULT_TYPE}}); a new error type needs an ADR.

| Code / status (api-spec.md) | Data layer (exception) | Returned to caller (failure / result) | State | Message key | REQ |
|---|---|---|---|---|---|
| <session expired code> | | | | | |
| Network lost | | | | | |
| Timeout | | | | | |

## Files
- Datasource: `{{FEATURES_DIR}}<f>/…`
- Model: `{{FEATURES_DIR}}<f>/…`
- Mapper (if the feature uses mappers): `{{FEATURES_DIR}}<f>/…`
- Entity: `{{FEATURES_DIR}}<f>/…`

## Changelog
- YYYY-MM-DD — Draft created
