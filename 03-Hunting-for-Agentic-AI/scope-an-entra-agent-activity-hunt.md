# Scope a hunt for Microsoft Entra agent activity

> **TLP:CLEAR**

- **Published** 2026-12-04
- **Last updated** 2026-12-04

Start with a 45-minute review of one approved workflow. Test whether the agent-typed sign-ins observed in that window can be accounted for by the agent identities and resources in the workflow's inventory. Microsoft Entra Agent ID documents sign-in filters for Agent Identity, Agent Identity Blueprint, and Agent ID user. Record which categories the approved export covers before counting activity. [Microsoft Entra Agent ID logs](https://learn.microsoft.com/en-us/entra/agent-id/sign-in-audit-logs-agents)

## Collect the minimum evidence

1. Record the review window in UTC and the known workflow, expected resources, and inventory revision. Record an alias for each approved agent identity and its relationship to the blueprint.
2. For each observed sign-in, keep an event reference, UTC time, identity and resource aliases, agent category where documented, and recorded result. Use the inventory to tie an individual sign-in to an identity. Several agent identities can share one blueprint. Microsoft's agent identity inventory exposes parent blueprint information and links to the identity's sign-in and audit logs. [Agent identity inventory](https://learn.microsoft.com/en-us/entra/agent-id/agent-lists), [Microsoft Entra Agent ID logs](https://learn.microsoft.com/en-us/entra/agent-id/sign-in-audit-logs-agents)
3. Compare unmatched identities and resources with authorized rollout or maintenance records for the same window. Check that the relevant sign-in category was exported. Preserve ambiguous rows as leads for review and carry confirmed identity references forward for checking downstream requests.

## Synthetic review window

| Sign-in reference | Time UTC | Blueprint | Identity | Review |
| --- | --- | --- | --- | --- |
| `signin-1` | 02:09 | `blueprint-demo` | `agent-a` | Inventory maps the identity to the approved workflow. |
| `signin-4` | 02:18 | `blueprint-demo` | `agent-c` | Check the rollout record before attributing the sign-in to that workflow. |

Use 02:00 through 02:45 UTC for this fixture. The second row shares the blueprint and has its own identity. Record the evidence needed to map that identity and keep resource activity unresolved until there is a corresponding application or service record.

## References

- [Microsoft Entra Agent ID sign-in and audit logs](https://learn.microsoft.com/en-us/entra/agent-id/sign-in-audit-logs-agents)
- [Microsoft Entra Agent ID identity inventory](https://learn.microsoft.com/en-us/entra/agent-id/agent-lists)
