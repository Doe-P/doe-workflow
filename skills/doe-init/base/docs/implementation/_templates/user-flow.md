---
title: User Flow — <Feature>
feature: <feature_slug>
key: <KEY>
doc_type: user-flow
status: Draft            # Draft | In Review | Approved | Superseded
owner: Claude Code
approver: <developer GitHub handle>
approved_in:             # PR link
updated: YYYY-MM-DD
related: []
---

# User Flow — <Feature>

## Entry points & preconditions
- From: <route / screen / notification>
- Preconditions: logged in, account selected, permissions, …

`REQ` columns take `<KEY>-REQ-NN` or, when a step proves one criterion, `<KEY>-REQ-NN/AC-N`.

## Main flow
| Step | Screen (route path) | User action | System response | REQ |
|---|---|---|---|---|

## Alternative & error flows
| Trigger | Behaviour | REQ |
|---|---|---|
| Network lost | <existing connectivity behaviour> | |
| Session expired | <existing behaviour> | |
| Timeout / unknown result after submit | | |

## Diagram (optional)

```mermaid
flowchart TD
  A[Start] --> B[...]
```

## Changelog
- YYYY-MM-DD — Draft created
