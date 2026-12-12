# Detect Foundry model deployments outside approval

> **TLP:CLEAR**

- **Published** 2026-12-12
- **Last updated** 2026-12-12

Is a model deployed in a Microsoft Foundry resource without approval for that model and location? A deployment makes a model available for inference, so a new or changed deployment should be checked against the approved inventory. The Azure Activity Log shows a management change; a read-only deployment inventory shows what is deployed now, but neither proves that anyone used the model. [Microsoft Foundry deployment guide](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/deploy-foundry-models), [Azure Activity Log](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/activity-log)

## Required records and baseline

Use approved Azure Activity Log records for `Microsoft.CognitiveServices/accounts/deployments/write`, plus a read-only list of deployments under each Foundry resource. The Activity Log records management operations by default and can show an operation's status and resource ID. The deployment API exposes the model name, optional version, and provisioning state. Keep the source event and inventory references, resource alias, deployment alias, model name and version, Region, and effective approval revision. [Azure Activity Log schema](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/activity-log-schema), [Microsoft deployment list API](https://learn.microsoft.com/en-us/rest/api/aiservices/accountmanagement/deployments/list?view=rest-aiservices-accountmanagement-2024-10-01)

The baseline lists the permitted resource, Region, model, version or version policy, and deployment type. Record the approval dates. A deployment name can differ from its model name, so compare the model reported by the deployment rather than guessing from its label. [Microsoft Foundry deployment guide](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/deploy-foundry-models)

## Repeatable signal

1. On each successful deployment write and in a daily inventory check, read the current deployment record. Group repeated Activity Log entries for one operation so a start and final result do not create duplicate alerts.
2. Alert once when a deployment in `Succeeded` state lacks an approval for its actual model, version policy, resource, Region, or deployment type. Include the deployment and approval references.
3. If the write failed, or the deployment is gone before it can be read, report a failed attempt or an unresolved historical change. Look for approved request logs before claiming the model was used. [Azure Activity Log statuses](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/activity-log-schema), [Microsoft Foundry monitoring](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/monitor-models)

## Made-up example

| Current deployment | Approval | Interpretation |
| --- | --- | --- |
| Resource A has Model 1, version 1, ready | Same resource and model version | Expected deployment. |
| Resource A has Model 2, ready | Only Model 1 approved | Alert for an approval gap. |
| Write event failed; no deployment exists | No approval | Failed attempt, not a live deployment. |

These names are synthetic. Planned testing or a delayed approval update can explain a mismatch. Confirm the Activity Log event, current deployment, and change record before describing a scope violation. This rule covers Foundry model deployments under Cognitive Services accounts; it does not cover every Foundry serving path. A deployment can also disappear between inventory snapshots, and usage requires separate request evidence. [Microsoft Foundry deployment guide](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/deploy-foundry-models)

## References

- [Microsoft Foundry, deploy Foundry Models](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/deploy-foundry-models)
- [Azure Monitor Activity Log](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/activity-log)
- [Azure Activity Log event schema](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/activity-log-schema)
- [Microsoft deployment GET API, version 2024-10-01](https://learn.microsoft.com/en-us/rest/api/aiservices/accountmanagement/deployments/get?view=rest-aiservices-accountmanagement-2024-10-01)
- [Microsoft deployment list API, version 2024-10-01](https://learn.microsoft.com/en-us/rest/api/aiservices/accountmanagement/deployments/list?view=rest-aiservices-accountmanagement-2024-10-01)
- [Microsoft Foundry model monitoring](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/monitor-models)
