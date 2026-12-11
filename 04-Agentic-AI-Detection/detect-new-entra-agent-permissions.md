# Detect new permissions on an Entra agent identity

> **TLP:CLEAR**

- **Published** 2026-12-11
- **Last updated** 2026-12-11

Did a Microsoft Entra agent identity receive an application permission outside its approved set? A permission grant can expand what the agent is allowed to request, so review it promptly. The grant record shows a change in access; it does not show that the agent used the permission. [Microsoft Entra permission audit activities](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/app-perms-audit-logs), [Microsoft Entra agent permission grants](https://learn.microsoft.com/en-us/entra/agent-id/grant-application-permissions-agent-identity)

## Required records and baseline

Use approved Entra **audit logs** for the activity `Add app role assignment to the service principal`. An *app role assignment* grants an application permission to a service principal, the directory identity an application uses. Keep the event time, granted principal, resource, role, actor, result, and source record reference. Microsoft documents direct app role assignments for Entra agent identities. [Microsoft Entra permission audit activities](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/app-perms-audit-logs), [Microsoft Entra agent permission grants](https://learn.microsoft.com/en-us/entra/agent-id/grant-application-permissions-agent-identity)

Keep an approved list of agent identity object IDs and their allowed resource-and-role pairs, with the approval revision and effective dates. Use object IDs to identify the *recipient* of a grant; the person or app that made the change is a different role. Entra marks an agent identity as `agenticAppInstance` in supported agent audit fields. [Microsoft Entra Agent ID logs](https://learn.microsoft.com/en-us/entra/agent-id/sign-in-audit-logs-agents)

## Repeatable signal

1. For each successful grant event, resolve the recipient to an agent identity. If the recipient cannot be resolved, send the event for evidence review instead of guessing from its display name.
2. Compare the granted resource and role with the list approved **at the event time**. Alert once for each grant outside that list. Keep the audit reference and the approval revision in the alert.
3. Read the agent identity's current app role assignments to confirm whether the grant still exists. A later removal does not erase the earlier grant. [Microsoft Entra verification method](https://learn.microsoft.com/en-us/entra/agent-id/grant-application-permissions-agent-identity)

## Made-up example

| Grant event | Approved set | Interpretation |
| --- | --- | --- |
| Agent A receives `Records.Read` | `Records.Read` | Expected grant. |
| Agent A receives `Records.Write` | `Records.Read` | Alert and check the change approval. |
| Recipient ID is missing | `Records.Read` | Identity unresolved; check the original event. |

These names are synthetic. A planned rollout can explain an alert if the approval list was late. Confirm the original audit event, the change record, and the assignment before describing a permission increase. This check covers **direct application-permission grants** to known agent identities; it does not cover delegated grants, permissions inherited from a blueprint, or actual use of a permission. [Microsoft Entra agent identity permissions](https://learn.microsoft.com/en-us/entra/agent-id/grant-application-permissions-agent-identity)

## References

- [Microsoft Entra, application permission audit activities](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/app-perms-audit-logs)
- [Microsoft Entra Agent ID, grant application permissions](https://learn.microsoft.com/en-us/entra/agent-id/grant-application-permissions-agent-identity)
- [Microsoft Entra Agent ID logs](https://learn.microsoft.com/en-us/entra/agent-id/sign-in-audit-logs-agents)
