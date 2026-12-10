# Hunt for AI app consent outside approval

> **TLP:CLEAR**

- **Published** 2026-12-09
- **Last updated** 2026-12-09

In a seven-day review, ask whether an AI app received Microsoft Entra permissions beyond what your organization approved. Entra audit logs distinguish user consent, delegated permission grants, and app-only role assignments. A grant shows an access right; it does not prove that the app read data. [Microsoft permission audit logs](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/app-perms-audit-logs)

## What to check

1. In an approved, read-only audit export, review successful `Consent to application`, `Add delegated permission grant`, and `Add app role assignment to the service principal` events from the seven-day window. Keep the event reference, time, app or service-principal identifier, target resource, permission, and result where available. [Microsoft permission audit logs](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/app-perms-audit-logs)
2. Compare the exact app identifier and permission with the approval and change record that applied at that time. Confirm the product's AI purpose from a reviewed product record; its display name alone is a weak clue.
3. For an unexplained grant, check the relevant sign-in records for authentication activity. Microsoft describes sign-ins by identity, client application, and target resource. Use the target service's audit records before claiming a data read or change. [Microsoft Entra sign-in logs](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-sign-ins)

## Made-up example

| What the records show | What it means | Next check |
| --- | --- | --- |
| App A has a grant matching an approved change. | Expected grant. | Keep the approval and audit references together. |
| App B has a successful grant with no matching approval. | Possible approval gap. | Verify the current grant, app owner, and any use. |
| App C has a failed consent event. | An attempt was recorded; a grant is not established. | Look for a later successful event. |

An outdated inventory can make an approved app look unexpected. Missing sign-in or resource logs leave use and impact unresolved. Record those limits rather than treating a grant as proof of data access.

## References

- [Microsoft Entra application permission audit logs](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/app-perms-audit-logs)
- [Microsoft Entra sign-in logs](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-sign-ins)

