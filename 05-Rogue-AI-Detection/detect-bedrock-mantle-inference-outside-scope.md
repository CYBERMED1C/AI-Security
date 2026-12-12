# Detect Bedrock Mantle inference outside approved scope

> **TLP:CLEAR**

- **Published** 2026-12-12
- **Last updated** 2026-12-12

Did someone send a model request through an Amazon Bedrock Mantle project outside its approved model or project scope? A CloudTrail `CreateInference` event can show the requested model and project, which gives a repeatable lead to review. It records an API request, not the prompt, generated answer, or final business effect. [AWS Bedrock Mantle CloudTrail guide](https://docs.aws.amazon.com/bedrock/latest/userguide/logging-cloudtrail-mantle.html)

## Required records and baseline

Use approved AWS CloudTrail **data events** for the `bedrock-mantle` endpoint. Enable data-event capture for the `AWS::BedrockMantle::Project` resource type across the governed accounts and Regions; a selector limited to known projects can miss a new project. These events are not collected by default. Keep only the event reference, time, account and Region aliases, project alias, caller identity alias, requested model, and any error status in review output. AWS documents `CreateInference` with `requestParameters.model` and the project resource in its example event. [AWS Bedrock Mantle CloudTrail guide](https://docs.aws.amazon.com/bedrock/latest/userguide/logging-cloudtrail-mantle.html)

Keep the approved project-to-model list, permitted caller identities, effective dates, and policy revision. A model name alone is not approval: the project and caller must also match.

## Repeatable signal

1. Select `CreateInference` API-call events from `bedrock-mantle.amazonaws.com`. Deduplicate repeat deliveries using the CloudTrail event ID. If the model or project is missing, mark the record unresolved.
2. Compare the project, requested model, and caller identity with the approval effective at the event time. Alert once per request when a known value is outside that scope; include the original event and policy references.
3. Mark events with an API error as **failed attempts**. For other events, say **request observed** until a permitted service record confirms a completed inference. Do not infer an answer from the CloudTrail request alone.

## Made-up example

| Request | Approved scope | Interpretation |
| --- | --- | --- |
| Project A requests Model 1 as Role A | Project A, Model 1, Role A | Expected request. |
| Project A requests Model 2 as Role A | Project A, Model 1, Role A | Alert for an out-of-scope model request. |
| Project B has no data-event capture; no request record is available | Unknown | Coverage gap; no absence-of-use claim. |

These names are synthetic. A temporary evaluation approval or stale model inventory can explain a signal. Validate the original event and approval before calling the activity unapproved. This rule covers only captured Bedrock Mantle `CreateInference` calls. The separate `bedrock-runtime` endpoint logs common inference calls as **management events** with a different event source; a rule limited to Bedrock Runtime will miss Mantle traffic. [AWS endpoint logging differences](https://docs.aws.amazon.com/bedrock/latest/userguide/logging-cloudtrail-mantle.html)

## References

- [AWS, monitor Bedrock Mantle API calls with CloudTrail](https://docs.aws.amazon.com/bedrock/latest/userguide/logging-cloudtrail-mantle.html)
