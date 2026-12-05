# Verify upload outcomes during an AI app hunt

> **TLP:CLEAR**

- **Published** 2026-12-05
- **Last updated** 2026-12-05

For the 14:00–15:00 UTC review, examine approved data loss prevention (DLP) metadata for the app lead. Microsoft Purview Endpoint DLP documents a protected-file upload activity whose rule can also cover access from an unallowed browser. Verify the actual recorded operation and applicable policy in the source event before calling it an upload attempt. [Microsoft Purview Endpoint DLP overview](https://learn.microsoft.com/en-us/purview/endpoint-dlp-learn-about), [Network evidence review](validate-ai-app-network-evidence.md)

## Verify the event and outcome

1. Match the destination alias, event reference, and time to the approved hunt scope. Keep only the operation, recorded decision, policy revision, and any approved destination receipt reference in the review copy.
2. Verify the disposition recorded for the individual attempt. Microsoft documents `Audit only`, `Block`, and `Block with override` as policy actions and points to Activity Explorer for evidence of an actual block or override. Check the effective policy and the observed action together. [Microsoft DLP policy reference](https://learn.microsoft.com/en-us/purview/dlp-policy-reference), [Microsoft guidance for validating block and override events](https://learn.microsoft.com/en-us/purview/endpoint-dlp-create-policy-unauthorized-data-sharing)
3. Check a matching, approved destination event when the hunt needs a transfer outcome. A destination audit record explicitly confirming file receipt supports a completed transfer for that operation. Keep the receipt unresolved when the available evidence stops at the endpoint policy decision.

## Synthetic outcome review

All rows refer to `app-b` within the same review window.

| Event | Source event evidence | Supported finding |
| --- | --- | --- |
| `dlp-1` | 14:22 protected-file upload attempt with recorded block | The endpoint blocked the observed attempt. |
| `dlp-2` | 14:34 attempted upload permitted under audit-only handling, with no receipt in the export | The endpoint permitted the operation. Destination receipt is unresolved. |
| `dlp-3` | 14:42 permitted upload with matching service audit record `receipt-3` confirming file receipt | One transfer is confirmed for the recorded operation. The file contents remain unknown in this fixture. |

Document where each observation came from and whether the relevant endpoint and destination were covered in the window. For each conclusion, retain its approved source reference and the evidence still needed to assess impact.

## References

- [Microsoft Purview Endpoint DLP activities](https://learn.microsoft.com/en-us/purview/endpoint-dlp-learn-about)
- [Microsoft Purview DLP policy reference](https://learn.microsoft.com/en-us/purview/dlp-policy-reference)
- [Microsoft Purview guidance for reviewing block and override events](https://learn.microsoft.com/en-us/purview/endpoint-dlp-create-policy-unauthorized-data-sharing)
