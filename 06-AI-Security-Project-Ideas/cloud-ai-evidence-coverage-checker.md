# Project idea: cloud AI evidence coverage checker

> **TLP:CLEAR**

- **Published** 2026-12-12
- **Last updated** 2026-12-12

Can a reviewer tell which approved cloud AI routes have enough records for a scope check? Build a small offline checker that compares the expected evidence with the logging and inventory feeds actually configured. It should report coverage gaps, not claim that missing events mean no model was used.

## Goal

Support the [Bedrock Mantle inference signal](../05-Rogue-AI-Detection/detect-bedrock-mantle-inference-outside-scope.md) and [Foundry deployment signal](../05-Rogue-AI-Detection/detect-foundry-model-deployments-outside-approval.md). Amazon Web Services (AWS) requires explicit CloudTrail data-event capture for Bedrock Mantle projects; Azure collects management Activity Log events by default, while a deployment inventory supplies current model details. [AWS CloudTrail guide](https://docs.aws.amazon.com/bedrock/latest/userguide/logging-cloudtrail-mantle.html), [Azure Activity Log](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/activity-log), [Microsoft deployment API](https://learn.microsoft.com/en-us/rest/api/aiservices/accountmanagement/deployments/list?view=rest-aiservices-accountmanagement-2024-10-01)

## Safe synthetic inputs

Use invented comma-separated value (CSV) rows for expected routes, observed capture settings, and feed check times. A route row names a source type, account or resource alias, project alias when relevant, and required record type. Include only fake identifiers and timestamps; no prompts, tool results, cloud account IDs, or credentials.

## First version

1. Read the three CSV files locally. For each Bedrock Mantle project, look for a CloudTrail data-event selector that includes it, either directly or by covering all projects in the account. For each Foundry resource, look for an Activity Log feed and a recent read-only deployment inventory snapshot.
2. Produce one row per expected route: **covered** when required feeds are present and fresh, **gap** when a required feed is absent, or **unknown** when a setting or check time cannot be verified. Include a short reason and synthetic source reference.
3. Keep route types separate. A Foundry deployment record shows a deployed model; a Bedrock Mantle `CreateInference` event shows a request. Do not merge them into a single count of completed model uses.

## Completion check

| Made-up input | Expected result |
| --- | --- |
| Mantle Project A has a matching data-event selector and fresh feed check | Covered. |
| Mantle Project B has no data-event selector | Gap. |
| Foundry Resource C has an Activity Log feed but no inventory check time | Unknown. |

The first version is complete when those cases return the stated results and every output row names its missing or verified evidence. **Covered** means the planned sources appear configured and fresh; it is not proof that every request was captured.

## References

- [AWS, monitor Bedrock Mantle API calls with CloudTrail](https://docs.aws.amazon.com/bedrock/latest/userguide/logging-cloudtrail-mantle.html)
- [Azure Monitor Activity Log](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/activity-log)
- [Microsoft deployment list API, version 2024-10-01](https://learn.microsoft.com/en-us/rest/api/aiservices/accountmanagement/deployments/list?view=rest-aiservices-accountmanagement-2024-10-01)
