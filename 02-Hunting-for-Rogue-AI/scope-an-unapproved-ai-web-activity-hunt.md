# Scope a hunt for unapproved AI web activity

> **TLP:CLEAR**

- **Published** 2026-12-05
- **Last updated** 2026-12-05

Test a narrow hypothesis in an approved 60-minute window. Look for traffic mapped to a generative AI app whose use was unapproved or lacks a recorded approval for the observed group. Microsoft documents a Generative AI category in Defender for Cloud Apps and describes Cloud Discovery as matching supplied traffic logs to the app catalog. The reports cover the imported sources and recognized apps. [Microsoft guidance on managing generative AI apps](https://learn.microsoft.com/en-us/copilot/manage/manage-generative-ai-apps), [Cloud Discovery overview](https://learn.microsoft.com/en-us/defender-cloud-apps/set-up-cloud-discovery)

## Start with the approval record

1. Record the window, approved telemetry sources, covered group aliases, and approval register revision. Capture the app and workflow scope that applied during that window, including authorized trials.
2. For each discovery lead, record the app alias, whether the catalog mapping is verified, the reported time range, and the original traffic source. Use a narrow approved export when a report summarizes a longer period. Microsoft's snapshot report documentation recommends destination URLs for app mapping and describes how missing source fields limit visibility. Keep the confirmed app mapping and a sanitized reference in the review copy. [Cloud Discovery snapshot report requirements](https://learn.microsoft.com/en-us/defender-cloud-apps/create-snapshot-cloud-discovery-reports)
3. Classify each row by verified approval scope. An explicit out-of-scope approval result supports a policy lead. If the register has no matching entry, mark approval as unknown and check the owner record. Carry the underlying transaction references forward for the next review.

## Synthetic review window

Use 14:00–15:00 UTC, with 15:00 excluded. The approved inventory covers `group-demo` and uses `register-r2`.

| App | Discovery evidence in the window | Approval evidence | Next check |
| --- | --- | --- | --- |
| `app-a` | Catalog match in the approved export | Approved for this group | Verify the observed group is within the recorded scope. |
| `app-b` | Catalog match in the approved export | Missing approval record | Confirm the app mapping and check for a documented trial. |

Close this step with the window, the evidence source, and the approval status of each lead. Use the original request record to determine what was observed at the network boundary.

## References

- [Microsoft guidance on managing generative AI apps](https://learn.microsoft.com/en-us/copilot/manage/manage-generative-ai-apps)
- [Microsoft Defender for Cloud Apps Cloud Discovery overview](https://learn.microsoft.com/en-us/defender-cloud-apps/set-up-cloud-discovery)
- [Microsoft Cloud Discovery snapshot report requirements](https://learn.microsoft.com/en-us/defender-cloud-apps/create-snapshot-cloud-discovery-reports)
