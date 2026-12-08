# Scope an AI-assisted Bedrock invocation hunt

> **TLP:CLEAR**

- **Published** 2026-12-08
- **Last updated** 2026-12-08

Investigate a 30-minute increase in accepted requests to the Amazon Bedrock runtime. Test whether the observed series exceeds the expected range for comparable runs of the approved workload. AWS documents that the runtime's `Invocations` metric counts requests accepted for processing, including some requests that later fail. Keep completed outcomes as a separate evidence question. [Amazon Bedrock runtime metrics](https://docs.aws.amazon.com/bedrock/latest/userguide/monitoring-runtime-metrics.html)

## Set the scope and hypothesis

1. Select an approved account and Region, a model series, and an aligned UTC interval. Record the namespace, exact dimension set, unit, period, statistic, and reference run. CloudWatch identifies metrics by their dimensions and aggregates statistics over the selected periods. [CloudWatch metric concepts](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch_concepts.html)
2. Write an expected range from comparable runs or an approved job schedule. Record the workload and release notes that could explain a change, with sanitized aliases and references.
3. Give the AI only the approved aggregate rows, expected range, and sanitized change references. Have it propose plausible explanations and identify evidence that would distinguish them. Check each proposed explanation against the approved job or service records.

## Synthetic investigation window

Use 14:00 through 14:30 UTC, with 14:30 excluded. The synthetic baseline is at most 40 accepted invocations per five-minute period for the same series.

| Period start UTC | Accepted requests | Hunt decision |
| --- | --- | --- |
| 14:05 | 25 | Within the fixture range. |
| 14:10 | 80 | Review the contributing workloads. |
| 14:15 | 74 | Check the scheduled job and request evidence. |
| 14:20 | Missing | Mark the metric coverage gap. |

A scheduled batch and repeated client submissions are separate hypotheses for the elevated periods. End the planning step with the exact series, the affected periods, and a short evidence list for each hypothesis.

## References

- [Amazon Bedrock runtime metric definitions](https://docs.aws.amazon.com/bedrock/latest/userguide/monitoring-runtime-metrics.html)
- [Amazon CloudWatch metric concepts](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch_concepts.html)
