# Detect repeated AI-agent tool failures

> **TLP:CLEAR**

- **Published** 2026-12-06
- **Last updated** 2026-12-06

Flag a streak of failed executions for one agent action. AWS's engineering guidance explains why bounded retries can recover from transient faults and why retries can increase load during an outage. Treat this signal as an investigation lead and compare it with the workflow's retry policy. [AWS guidance on timeouts and retries](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)

## Required telemetry

Use approved execution records from the tool gateway or application. Keep the workflow revision, run alias, stable action alias, tool alias, ordered attempt number, completion timestamp, normalized outcome, and source event reference. Derive the attempt number from trusted execution records. OpenTelemetry's GenAI tool-execution conventions are in **Development** and define `gen_ai.tool.call.id` for an identifier supplied by the model or provider. Use that field for correlation when available and retain your independently defined execution attempt identity. [OpenTelemetry GenAI tool execution conventions](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/execute-tool.md)

## Signal logic

1. Group executions by run, action, and tool. Deduplicate identical copies of the same attempt. If two copies disagree on timing or outcome, send that group for evidence review.
2. Order attempts by sequence and verify their completion times. A sequence gap, unknown outcome, or successful attempt breaks the known failure streak.
3. In this fixture, emit one signal when three consecutive failed attempts span 120 seconds or less. Give the reviewer the three attempt references and the applicable retry policy. Set production thresholds from the approved retry budget for each workflow.

## Synthetic validation

| Attempts in order | Expected result |
| --- | --- |
| Errors at seconds 0, 45, and 120 on attempts 1–3 | Signal on attempt 3. |
| Error, success, error, error on attempts 1–4 | No qualifying streak. |
| Two identical copies of attempt 1, followed by error on attempt 2 | Two distinct attempts. |
| Errors on attempts 1, 3, and 4 | Coverage gap at attempt 2. |

Verify a candidate against the gateway's original execution records and the retry policy active for that run. A known service outage or approved backoff can explain repeated failures. Check those cases before attributing the behavior to the agent. Traces may be sampled, so a missing span leaves execution coverage uncertain. Document sampling and gateway coverage when reporting results. [AWS guidance on retries and backoff](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/), [OpenTelemetry sampling](https://opentelemetry.io/docs/concepts/sampling/)

## References

- [AWS Builders’ Library, timeouts, retries, and backoff](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
- [OpenTelemetry GenAI tool execution conventions](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/execute-tool.md)
- [OpenTelemetry sampling](https://opentelemetry.io/docs/concepts/sampling/)
