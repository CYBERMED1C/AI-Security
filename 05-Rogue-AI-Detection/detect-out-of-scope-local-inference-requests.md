# Detect completed local inference outside caller scope

> **TLP:CLEAR**

- **Published** 2026-12-07
- **Last updated** 2026-12-07

Flag a completed inference operation when verified caller evidence places the request outside the service's approved scope. OpenTelemetry's HTTP server conventions define a matched route template where available and a response status when one was sent or received. Use a trusted runtime event for the inference classification and completion outcome. HTTP 202 indicates acceptance for processing, with completion still pending at the time of the response. [OpenTelemetry HTTP server span conventions](https://opentelemetry.io/docs/specs/semconv/http/http-spans/), [RFC 9110 § 15.3.3](https://www.rfc-editor.org/rfc/rfc9110.html#name-202-accepted)

## Required telemetry and baseline

Use approved service records with a service alias, request reference, normalized operation class, authenticated caller or verified scope, completion state, and source event reference. Compare the verified caller with the policy version effective at request time. Keep approved health checks and monitoring operations in their own class. Use metadata from the service and authorization records for validation.

## Signal logic

In a known service scope, group by request reference. Collapse identical deliveries and send conflicting outcomes for evidence review. Emit one signal only for a recorded inference completion with a confirmed outside-scope decision. Retain the completion and scope references for the reviewer. [Listener-scope signal](detect-local-inference-listener-scope.md)

### Synthetic offline validation

```python
rows = [
    ("req-1", "inference", "out_of_scope", "completed"),
    ("req-1", "inference", "out_of_scope", "completed"),
    ("req-2", "inference", "approved", "completed"),
    ("req-3", "inference", "out_of_scope", "pending"),
    ("req-4", "health", "approved", "completed"),
    ("req-5", "inference", "unknown", "completed"),
    ("req-6", "inference", "out_of_scope", "failed"),
    ("req-7", "inference", "out_of_scope", "completed"),
    ("req-7", "inference", "out_of_scope", "failed"),
]

by_request = {}
for request, operation, scope, completion in rows:
    observation = (operation, scope, completion)
    if request in by_request and by_request[request] != observation:
        by_request[request] = None
    else:
        by_request[request] = observation


def classify(observation):
    if observation is None:
        return "evidence_unresolved"
    operation, scope, completion = observation
    if operation == "health":
        return "outside_signal_scope"
    if operation != "inference" or completion == "pending":
        return "evidence_unresolved"
    if completion == "failed":
        return "no_completed_inference"
    if completion != "completed" or scope not in {"approved", "out_of_scope"}:
        return "evidence_unresolved"
    return "scope_signal" if scope == "out_of_scope" else "scope_match"


report = {request: classify(observation) for request, observation in by_request.items()}
assert report == {
    "req-1": "scope_signal",
    "req-2": "scope_match",
    "req-3": "evidence_unresolved",
    "req-4": "outside_signal_scope",
    "req-5": "evidence_unresolved",
    "req-6": "no_completed_inference",
    "req-7": "evidence_unresolved",
}
```

Verify the original completion and authorization records before reporting an impact. An approved integration or health check can account for unexpected traffic. Coverage depends on authenticated caller attribution, runtime logging, and support for async or streamed completion events. If the records end at request acceptance, keep the final outcome unresolved.

## References

- [OpenTelemetry semantic conventions for HTTP server spans](https://opentelemetry.io/docs/specs/semconv/http/http-spans/)
- [RFC 9110 § 15.3.3, 202 Accepted](https://www.rfc-editor.org/rfc/rfc9110.html#name-202-accepted)
