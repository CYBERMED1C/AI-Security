# Corroborate a Bedrock invocation spike with audit evidence

> **TLP:CLEAR**

- **Published** 2026-12-08
- **Last updated** 2026-12-08

Review a bounded sample from the elevated periods in the 14:00–14:30 UTC window. For this method, select non-streaming `InvokeModel` requests from the approved application and CloudTrail exports. AWS documents `InvokeModel` as a CloudTrail management event for Bedrock Runtime. CloudTrail's `requestID` is the service request identifier when present. Its `eventID` identifies the audit record. [Bedrock CloudTrail event documentation](https://docs.aws.amazon.com/bedrock/latest/userguide/logging-using-cloudtrail.html), [CloudTrail record contents](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-record-contents.html), [Metric alignment review](align-bedrock-invocation-metric-evidence.md)

## Correlate and validate the sample

1. Match the observed service request identifier across records when the application records it. Check account, Region, operation, and expected timing before accepting the link. Use matching aliases in the sanitized review copy.
2. Review the recorded application outcome for the matched request. Preserve the approved source references. Treat the audit record as evidence of the API operation and verify any completion claim with the available outcome evidence.
3. Compare matched requests with the authorized job window and release record. Use AI to organize candidate explanations and missing evidence. Have a reviewer check each proposed link and describe only the portion of the aggregate supported by the sample.

Keep this review on approved metadata. AWS documents that model invocation logging can include full request and response data for supported calls. Select the necessary identifiers, scope, and outcomes for review. [Amazon Bedrock model invocation logging](https://docs.aws.amazon.com/bedrock/latest/userguide/model-invocation-logging.html)

## Synthetic sample

| Observation | Evidence | Supported conclusion |
| --- | --- | --- |
| `request-a` | Scope and service request alias match. The application recorded completion. | One completed request is corroborated. |
| `request-b` | Scope and alias match. The application received a timeout and no completion record. | The API operation is linked. Completion remains unresolved. |
| `request-c` | The application record has no comparable request identifier. | Attribution is unresolved. |

Report how many records were reviewed, how many matched, and which questions remain open. An approved batch can explain matched traffic when the job records agree. Account for collection gaps and keep unmatched aggregate volume outside that attribution.

## References

- [AWS CloudTrail logging for Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/logging-using-cloudtrail.html)
- [AWS CloudTrail event fields and identifiers](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-record-contents.html)
- [Amazon Bedrock model invocation logging scope](https://docs.aws.amazon.com/bedrock/latest/userguide/model-invocation-logging.html)
