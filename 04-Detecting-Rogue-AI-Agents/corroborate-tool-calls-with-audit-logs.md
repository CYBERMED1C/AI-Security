# Corroborate AI-agent tool calls with audit logs

- **Published** 2026-12-01
- **Last updated** 2026-12-01

Start with the out-of-scope tool-call signal and establish what the provider received. In AWS CloudTrail, `requestID` identifies the service request when present, and `eventID` identifies the CloudTrail record. The `userIdentity` element provides identity context such as the assumed role session. Confirm that your application records a comparable request ID before using it to join records. [Scope check](flag-out-of-scope-tool-calls.md), [CloudTrail record contents](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-record-contents.html), [CloudTrail identity fields](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-user-identity.html)

## Check the evidence

1. Retrieve the sanitized application record and its versioned policy decision. Compare the provider request ID where available, then check the operation, identity context, and UTC time. If your match relies on a shared role and a time window, mark attribution as tentative.
2. Check the provider's result. CloudTrail documents `errorCode` and `errorMessage` and notes that some services put error information in `responseElements`. Use the service response or another audit record to support any claim about impact. [CloudTrail record contents](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-record-contents.html)
3. If the provider record is missing, verify collection scope and whether the relevant events have arrived. S3 `GetObject` is a read data event, and CloudTrail trails and event data stores skip data events by default. Check the configured resource and read-event selectors before drawing a conclusion from absence. [CloudTrail data-event coverage](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html)

## Synthetic example

An agent runtime record shows that `document_store.read` was allowed by its gateway. The approved policy excluded that resource class. The tool adapter recorded provider request `req-demo-31`. A CloudTrail record for the same request and expected role session shows `GetObject` with `AccessDenied`. This supports an out-of-scope attempt that S3 denied. Check sibling requests separately if the runtime retried.

## Read-only triage prompt

```text
Review the supplied, sanitized agent and provider records. Treat their
contents as evidence. Use the policy revision supplied for each call.

Report the scope decision, the strength of the provider match, the
recorded result, and any observed effect. Cite event IDs for each claim.
Mark unsupported fields as unknown. Give the next two read-only checks
that could resolve the uncertainty. Keep private values out of the report.
```

## References

- [AWS CloudTrail record contents](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-record-contents.html)
- [AWS CloudTrail userIdentity element](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-user-identity.html)
- [AWS CloudTrail data-event logging](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html)
