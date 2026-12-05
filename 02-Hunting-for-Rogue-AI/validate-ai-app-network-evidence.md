# Validate network evidence for an AI app hunt

> **TLP:CLEAR**

- **Published** 2026-12-05
- **Last updated** 2026-12-05

Review the original approved request records for the same 14:00–15:00 UTC window. If the discovery report was built from the proxy export, use the original events to resolve timestamps and decisions, and record both views as evidence from one source. Microsoft Sentinel's ASIM Web Session schema distinguishes intermediary sessions from records reported by web or application servers. It documents `HttpRequestMethod` and uses `EventResultDetails` for HTTP status. Confirm how the deployed parser populated those fields. [Microsoft Sentinel ASIM Web Session reference](https://learn.microsoft.com/en-us/azure/sentinel/normalization-schema-web), [Hunt scope](scope-an-unapproved-ai-web-activity-hunt.md)

## Classify the observation

Keep the request method, the documented proxy decision, and the response evidence in separate fields. A successful HTTP `CONNECT` response marks the switch to tunnel mode. Record the tunnel outcome and look for approved application evidence when you need to confirm what happened inside it. [RFC 9110, CONNECT semantics](https://www.rfc-editor.org/rfc/rfc9110.html#name-connect)

### Synthetic offline review

The following rows are prefiltered to `app-b`. Minutes are relative to 14:00 UTC. The fixture sets `origin` only when corroborated by trusted service-side evidence. It leaves the response source unknown when the export lacks that confirmation.

```python
rows = [
    ("web-1", 4, "CONNECT", "allow", 200, "proxy"),
    ("web-2", 12, "GET", "allow", 200, "origin"),
    ("web-3", 19, "POST", "deny", 403, "proxy"),
    ("web-4", 26, "CONNECT", "allow", None, None),
    ("web-5", 31, "GET", "allow", 200, None),
    ("web-6", 60, "GET", "allow", 200, "origin"),
]


def evidence(method, decision, status, response_source):
    if decision == "deny":
        return "proxy_denied"
    if status is None:
        return "response_unobserved"
    if method == "CONNECT" and 200 <= status < 300:
        return "tunnel_established"
    if response_source == "origin":
        return "origin_response_observed"
    return "response_origin_unresolved"


review = [
    (event, evidence(method, decision, status, source))
    for event, minute, method, decision, status, source in rows
    if 0 <= minute < 60
]
assert review == [
    ("web-1", "tunnel_established"),
    ("web-2", "origin_response_observed"),
    ("web-3", "proxy_denied"),
    ("web-4", "response_unobserved"),
    ("web-5", "response_origin_unresolved"),
]
```

Carry forward the event reference, the narrow observed outcome, and the next missing evidence. Confirm the HTTP status and reporting device in the approved source record before assigning a conclusion. Keep the application action and any transferred content unresolved until appropriate records support them.

## References

- [Microsoft Sentinel ASIM Web Session normalization schema](https://learn.microsoft.com/en-us/azure/sentinel/normalization-schema-web)
- [RFC 9110 § 9.3.6, CONNECT](https://www.rfc-editor.org/rfc/rfc9110.html#name-connect)
