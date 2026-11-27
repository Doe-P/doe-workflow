---
title: API Specification — <Feature>
feature: <feature_slug>
key: <KEY>
doc_type: api-spec
status: Draft            # Draft | In Review | Approved | Superseded
owner: Claude Code
approver: <developer GitHub handle>
approved_in:             # PR link
updated: YYYY-MM-DD
related: []
---

# API Specification — <Feature>

> Source of truth: `api/<backend doc>.md` (backend document kept verbatim, version/date: …).
> This file restates only what the app uses. Never invent fields: anything not in the
> backend doc goes to Open questions in requirements.md (`Blocks: G1` unless it can wait for a later gate).

## <METHOD> <path>
- **Constant:** `<name>` in `{{ENDPOINTS_FILE}}`
- **Auth:** <session token / none> · **Headers:** <…>
- **Success rule:** <exactly as the backend doc states, e.g. `code == "OK"`, or `success: true` + `status`>

### Request
| Field | Type | Required | Notes |
|---|---|---|---|

```json
{ }
```

### Response — success
| Field | Type | Nullable | Notes |
|---|---|---|---|

```json
{ }
```

### Errors
`REQ` takes `<KEY>-REQ-NN` or `<KEY>-REQ-NN/AC-N` (usually the criterion for that error).

| Code / status | Meaning | App behaviour | REQ |
|---|---|---|---|
| <session expired code> | Session expired | <as existing app behaviour> | |

## Changelog
- YYYY-MM-DD — Draft created
