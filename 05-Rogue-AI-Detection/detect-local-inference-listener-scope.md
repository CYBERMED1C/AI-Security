# Detect local inference listeners outside approved scope

> **TLP:CLEAR**

- **Published** 2026-12-07
- **Last updated** 2026-12-07

Flag a verified inference runtime with a permitted listener outside its approved binding scope. Windows Filtering Platform (WFP) documents Event 5154 for a permitted listen operation. Microsoft's archived Windows event reference describes the process ID, local address, port, and protocol fields. Validate those fields and event coverage against the deployed Windows build and approved collection. [Microsoft WFP auditing reference](https://learn.microsoft.com/en-us/windows/win32/fwp/auditing-and-logging), [Microsoft Event 5154 field reference](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-5154)

## Required telemetry and baseline

Keep the host alias, event time, process ID, sanitized binding class, protocol class, and source event reference. Use authorized process lifecycle evidence to associate the listen event with a verified runtime. For each deployment, record permitted binding classes and the effective policy revision. The fixture below uses a loopback-only approval.

## Signal logic

1. Normalize the process IDs from the two sources. On the same host, confirm that the listener timestamp falls within the verified lifetime of the process instance. Resolve ambiguous joins before assigning a runtime identity. Sysmon documents the process GUID and termination event fields that support lifecycle review. [Microsoft Sysmon event reference](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon), [Runtime start signal](detect-unapproved-local-inference-processes.md)
2. Compare the verified listener's local binding class with the policy. Emit a signal for a wider binding under the loopback-only approval.
3. Retain a single candidate per process instance and binding using the original listen evidence. Mark unknown bindings or unresolved process lifetimes for evidence review.

## Synthetic validation

| Observed evidence | Expected outcome |
| --- | --- |
| Verified runtime, permitted listen, wider binding under a loopback-only rule | Emit a binding-scope signal. |
| Verified runtime and a supported loopback binding | Record a scope match. |
| Verified runtime with a documented wider binding exception | Record the approved exception. |
| Listen event with an ambiguous process lifetime | Leave runtime attribution unresolved. |

Review the original WFP record and confirm the binding and runtime approval. Approved development or integration services can have broader bindings. Collection gaps limit which listeners can be assessed. Describe the result as a permitted listen operation. Use separate approved connection or service records when reporting network reachability or requests.

## References

- [Microsoft Windows Filtering Platform auditing](https://learn.microsoft.com/en-us/windows/win32/fwp/auditing-and-logging)
- [Microsoft Event 5154, archived field reference](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-5154)
- [Microsoft Sysmon process creation and termination events](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
