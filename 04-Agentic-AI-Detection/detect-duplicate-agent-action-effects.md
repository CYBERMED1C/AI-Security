# Detect duplicate effects from one AI-agent action

> **TLP:CLEAR**

- **Published** 2026-12-06
- **Last updated** 2026-12-06

Look for two independently confirmed state changes for an action expected to produce one. Retry attempts and downstream effects have different evidence. AWS describes how some idempotent API contracts use a caller-provided identifier to recognize retries and return an equivalent response. Stripe documents that API v1 can return a saved result for a retry with the same key once execution has begun. Verify the service's documented behavior before interpreting repeated responses. [AWS guidance on idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/), [Stripe API idempotency documentation](https://docs.stripe.com/api/idempotent_requests)

## Required telemetry

Use an approved action record with a stable logical action alias, workflow scope, expected effect count, and relevant policy revision. From the downstream audit source, retain the completion time, evidence reference, provider scope alias, and a durable identity for each committed effect. Use an approved definition of an effect for the operation, such as one created object or one confirmed state transition.

## Signal logic

1. Select actions whose approved workflow contract expects one effect. Declare the correlation window based on that workflow's retry and reconciliation timing.
2. Link provider evidence to the same logical action using a documented, trusted correlation. Deduplicate copies by provider scope and effect identity.
3. Emit one signal when the count reaches two distinct confirmed effects. Retain both source event references. Mark missing intent or completion evidence as unresolved.

## Synthetic validation

| Recorded evidence | Expected result |
| --- | --- |
| `action-a` has confirmed effects `effect-1` and `effect-2` | Signal for the one-effect action. |
| Two deliveries refer to `action-b` and the same `effect-3` | One effect recorded. |
| Two approved actions each record their own effect | Evaluate each action in its own group. |
| Three client failures have no downstream completion record | Effect outcome unresolved. |

Confirm both effects in the approved provider audit records and confirm that the workflow intended a single effect. Routine redelivery, intentional fan-out, and independently approved actions can produce similar counts before grouping. Missing provider evidence or a correlation window that closes before final reconciliation limits coverage. [AWS guidance on late requests and idempotency](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/), [Tool failure signal](detect-repeated-agent-tool-failures.md)

## References

- [AWS Builders’ Library, making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)
- [Stripe API idempotency documentation, API v1 and v2 behavior](https://docs.stripe.com/api/idempotent_requests)
