# Link Entra agent sign-ins to Microsoft Graph requests

> **TLP:CLEAR**

- **Published** 2026-12-04
- **Last updated** 2026-12-04

For the 02:00–02:45 UTC review, start with approved Microsoft Graph request records for the window and the relevant Entra sign-in records. Microsoft's example correlates Graph `SignInActivityId` with sign-in `UniqueTokenIdentifier`. It includes service principal sign-ins and notes that some Graph activity has no matching sign-in record. Use the observed fields in your export and declare any earlier sign-in lookback used for the review. [Microsoft Graph activity-log correlation](https://learn.microsoft.com/en-us/graph/microsoft-graph-activity-logs-overview), [Hunt scope](scope-an-entra-agent-activity-hunt.md)

## Normalize the approved export

- Verify the directory partition before joining. In the documented Azure Monitor tables, Graph activity uses `AadTenantId` for the directory and `TenantId` for the Log Analytics workspace. Service principal sign-ins document the directory field as `AADTenantId`. Map them to a common sanitized alias in the approved export. [Graph activity table schema](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/microsoftgraphactivitylogs), [Service principal sign-in schema](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/aadserviceprincipalsigninlogs)
- Represent matching observed token identifiers with the same synthetic reference in both tables. Carry a request reference and the sign-in identity alias. Derive the agent classification from the reviewed sign-in or inventory evidence.

## Synthetic offline join

This fixture models the already bounded exports. A duplicate copy of an identical sign-in collapses to one record. An ambiguous match or missing key stays unresolved.

```python
sign_ins = [
    ("dir-a", "auth-1", "signin-1", "agent-a"),
    ("dir-a", "auth-1", "signin-1", "agent-a"),
    ("dir-b", "auth-1", "signin-2", "agent-b"),
    ("dir-a", "auth-2", "signin-3", "agent-a"),
    ("dir-a", "auth-2", "signin-4", "agent-c"),
]
requests = [
    ("dir-a", "req-1", "auth-1"),
    ("dir-b", "req-2", "auth-1"),
    ("dir-a", "req-3", "auth-2"),
    ("dir-a", "req-4", "auth-3"),
    ("dir-a", "req-5", None),
    ("dir-a", "req-6", "auth-1"),
    ("dir-a", "req-7", "auth-1"),
]

by_key = {}
for directory, auth_ref, sign_in, agent in sign_ins:
    if directory and auth_ref:
        by_key.setdefault((directory, auth_ref), set()).add((sign_in, agent))


def classify(directory, auth_ref):
    if not directory or not auth_ref:
        return "missing_key", None
    matches = by_key.get((directory, auth_ref), set())
    if len(matches) == 1:
        return "matched", next(iter(matches))
    return ("ambiguous" if matches else "unmatched"), None


report = [(request, *classify(directory, auth_ref))
          for directory, request, auth_ref in requests]
assert report == [
    ("req-1", "matched", ("signin-1", "agent-a")),
    ("req-2", "matched", ("signin-2", "agent-b")),
    ("req-3", "ambiguous", None),
    ("req-4", "unmatched", None),
    ("req-5", "missing_key", None),
    ("req-6", "matched", ("signin-1", "agent-a")),
    ("req-7", "matched", ("signin-1", "agent-a")),
]
```

Use the exact-match rows to retrieve the permitted request evidence. For unresolved rows, check export coverage and the bounded sign-in lookback first. Keep shared application names and close timestamps as leads for corroboration.

## References

- [Microsoft Graph activity logs and sign-in correlation](https://learn.microsoft.com/en-us/graph/microsoft-graph-activity-logs-overview)
- [Azure Monitor MicrosoftGraphActivityLogs schema](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/microsoftgraphactivitylogs)
- [Azure Monitor AADServicePrincipalSignInLogs schema](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/aadserviceprincipalsigninlogs)
