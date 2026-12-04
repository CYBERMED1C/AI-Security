# Validate outcomes of linked Microsoft Graph requests

> **TLP:CLEAR**

- **Published** 2026-12-04
- **Last updated** 2026-12-04

For the same 02:00–02:45 UTC hunt window, examine the approved Graph records for requests linked to an agent sign-in. Record the request reference, HTTP method, normalized resource class, and recorded status. The Graph activity schema provides `RequestId`, `RequestMethod`, and `ResponseStatusCode`. Microsoft notes that request URIs can contain sensitive information. Keep resource classes and sanitized references in the review copy. [Graph activity table schema](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/microsoftgraphactivitylogs), [Microsoft Graph activity-log handling guidance](https://learn.microsoft.com/en-us/graph/microsoft-graph-activity-logs-overview), [Sign-in correlation](link-entra-agent-sign-ins-to-graph-requests.md)

## Check the outcome of each request

1. Use request-level results when a batch is involved. The activity schema's `OperationId` can be shared by requests in a batch. Microsoft Graph documents that a batch response can return HTTP 200 even when individual requests fail. [Graph activity table schema](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/microsoftgraphactivitylogs), [Microsoft Graph JSON batching](https://learn.microsoft.com/en-us/graph/json-batching)
2. Record HTTP 202 as accepted for processing. Keep completion and impact unresolved until an approved operation record or resource audit event confirms the result. [RFC 9110, HTTP 202 semantics](https://www.rfc-editor.org/rfc/rfc9110.html#name-202-accepted)
3. Compare each result with the workflow scope recorded for that window. Cite the source event and note any missing evidence. A recorded read success supports the request outcome. Use separate evidence when reporting which records were returned or what changed.

## Synthetic outcome review

| Request | Operation | Recorded status | Supported conclusion |
| --- | --- | --- | --- |
| `req-1` | `batch-a` | GET 200 | The individual read succeeded. The returned contents are unknown from the supplied metadata. |
| `req-6` | `batch-a` | GET 403 | This individual request recorded a forbidden response. Review the authorization evidence if the reason matters. |
| `req-7` | `operation-b` | POST 202 | Processing was accepted. Look for the approved downstream result before describing impact. |

Use the batch identifier to keep related rows together and preserve one finding per request. In this fixture the shared operation contains two distinct outcomes.

## References

- [Azure Monitor MicrosoftGraphActivityLogs schema](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/microsoftgraphactivitylogs)
- [Microsoft Graph activity logs and sensitive request metadata](https://learn.microsoft.com/en-us/graph/microsoft-graph-activity-logs-overview)
- [Microsoft Graph JSON batching](https://learn.microsoft.com/en-us/graph/json-batching)
- [RFC 9110 § 15.3.3, 202 Accepted](https://www.rfc-editor.org/rfc/rfc9110.html#name-202-accepted)
