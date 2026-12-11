# Detect Security Copilot agent trigger changes

> **TLP:CLEAR**

- **Published** 2026-12-11
- **Last updated** 2026-12-11

Did a Microsoft Security Copilot agent's trigger change without an approved plan? A *trigger* is the event or schedule that starts an agent workflow. An audit event can show that someone changed a trigger; it does not prove that the agent ran or reveal the exact effect of the change. [Microsoft Security Copilot agent terms](https://learn.microsoft.com/en-us/copilot/security/security-copilot-application-card-agents), [Microsoft Purview audit operations](https://learn.microsoft.com/en-us/purview/audit-log-activities)

## Required records and baseline

Use approved Microsoft Purview audit records for Security Copilot agent trigger creation, update, and deletion. Microsoft lists the operations `CreateCopilotforSecurityAgentTrigger`, `UpdateCopilotforSecurityAgentTrigger`, and `DeleteCopilotForSecurityAgentTrigger`. Keep the event time, operation, actor, agent and trigger references when available, result, and original audit record reference. [Microsoft Purview audit operations](https://learn.microsoft.com/en-us/purview/audit-log-activities)

Keep a versioned list of approved agents and triggers, including when each change was authorized. Save a minimal configuration snapshot for comparison, especially before a deletion. Security Copilot supports scheduled and manual agent runs, so define the expected trigger for each agent. [Microsoft Security Copilot agent terms](https://learn.microsoft.com/en-us/copilot/security/security-copilot-application-card-agents), [Microsoft agent management](https://learn.microsoft.com/en-us/copilot/security/agents-manage)

## Repeatable signal

1. Match each successful trigger-change event to an agent and the approval that was in force at the event time. If the audit record lacks a reliable agent or trigger reference, queue a manual check.
2. Alert if there is no matching approval, or if a current or saved trigger configuration differs from the approved trigger type or schedule. Include the audit and configuration references.
3. If the concern is that an agent actually ran, check its run history separately. Do not infer a run from a trigger-change event.

## Made-up example

| Audit and configuration | Approval | Interpretation |
| --- | --- | --- |
| Scheduled trigger updated to a daily run | Daily run approved | Expected change. |
| Trigger created for Agent B | No matching approval | Alert for configuration review. |
| Trigger deleted; no earlier snapshot | Approval unknown | Change recorded; prior behavior unresolved. |

These examples are synthetic. Routine setup, schedule tuning, or migration can explain a change. Review the original audit event and the agent configuration with the owner before attributing intent. This signal applies to **Security Copilot agent triggers**, not every Microsoft Copilot product. Missing audit coverage, delayed records, or absent configuration snapshots limit what can be concluded. [Microsoft Purview audit operations](https://learn.microsoft.com/en-us/purview/audit-log-activities)

## References

- [Microsoft Purview, Security Copilot agent audit operations](https://learn.microsoft.com/en-us/purview/audit-log-activities)
- [Microsoft Security Copilot agent application card](https://learn.microsoft.com/en-us/copilot/security/security-copilot-application-card-agents)
- [Microsoft Security Copilot agent management](https://learn.microsoft.com/en-us/copilot/security/agents-manage)
