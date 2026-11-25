---
title: Testing Strategy — <Feature>
feature: <feature_slug>
key: <KEY>
doc_type: testing-strategy
status: Draft            # Draft | In Review | Approved | Superseded
owner: Claude Code
approver: <developer GitHub handle>
approved_in:             # PR link
updated: YYYY-MM-DD
related: []
---

# Testing Strategy — <Feature>

## 1. Automated tests (mirror lib/ under test/)
| Layer | What to test | Tools |
|---|---|---|
| DataSource | success, failure code, null data, exception | {{TEST_LIBS}} (mock {{NETWORK_CLIENT}}) |
| Repository | success/failure mapping, model → entity | {{TEST_LIBS}} |
| UseCase | forwards params | {{TEST_LIBS}} |
| State ({{STATE_LIB}}) | state transitions | {{TEST_LIBS}} |
| Models / mappers / policies | fromJson/toJson, edge cases | flutter_test |

A bug fix needs a test that fails on the commit before the fix.

## 2. Manual QA
- Environment: {{FLAVORS}}
- Devices: <{{PLATFORMS}}, real / simulator>
- Account and device state needed: <e.g. logged in, permissions granted>
- Permissions: <camera, location, contacts, notifications>

## 3. Test data & accounts
<Where test accounts come from. Never commit credentials.>

## 4. Requirement coverage
| REQ | Automated | Manual (TC IDs) |
|---|---|---|

## 5. Gates
`flutter analyze`: 0 errors, no new issues vs baseline · `flutter test --reporter json`: all pass

## Changelog
- YYYY-MM-DD — Draft created
