# Project idea: AI app approval gap checker

> **TLP:CLEAR**

- **Published** 2026-12-09
- **Last updated** 2026-12-09

Build a small offline checker that compares observed AI app identifiers with an approved inventory. Its output is a short review queue with evidence links and plain-language reasons. It should never claim that an app read data merely because it received a permission grant or appeared in a browser report.

## Goal

Help a reviewer spot possible approval gaps in [Microsoft Entra app grants](../02-Hunting-for-Rogue-AI/hunt-for-ai-app-consent-outside-approval.md) and [managed Chrome extensions](../02-Hunting-for-Rogue-AI/hunt-for-ai-browser-extensions-outside-approval.md) without opening every record by hand. Microsoft documents app-grant audit events, and Google documents an exportable Chrome extension report. [Microsoft audit logs](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/app-perms-audit-logs), [Chrome usage report](https://support.google.com/chrome/a/answer/9902456)

## Safe inputs

Use invented CSV rows. One file lists approved source type, stable app or extension ID, allowed scope, and approval dates. Another lists observed source type, ID, scope, event or report date, outcome, and a synthetic evidence reference. A reviewed product catalog marks whether each ID is an AI tool. Do not include real tenant names, users, prompts, or browsing data.

## First version

1. Read the CSV files locally. Match by source type and exact ID, then compare scope and approval dates.
2. Produce three results: **approved** when an effective approval matches, **review** when a confirmed AI tool has no matching approval, and **unknown** when classification, timing, or source coverage is missing.
3. Write a Markdown table with the result, one-sentence reason, and evidence reference. Never turn a Chrome report date into an install date or an Entra grant into a claim of data use.

## Completion check

| Made-up case | Expected result |
| --- | --- |
| Approved AI app with matching ID, scope, and date | Approved |
| Confirmed AI extension with no matching approval | Review |
| App with unknown purpose or missing report coverage | Unknown |

The first version is complete when those cases produce exactly the expected results and no output contains real identifiers.

## References

- [Microsoft Entra application permission audit logs](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/app-perms-audit-logs)
- [Chrome app and extension usage report](https://support.google.com/chrome/a/answer/9902456)

