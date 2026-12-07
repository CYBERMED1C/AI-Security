# Detect unapproved local inference process starts

> **TLP:CLEAR**

- **Published** 2026-12-07
- **Last updated** 2026-12-07

Flag starts of verified local inference software that fall outside its approved deployment scope. Microsoft documents built-in Sysmon as an optional feature for Windows 11 and Windows Server 2025. Its Process Create event, Event ID 1, provides process identity and executable hash evidence. Check the Sysmon variant and configuration in use before counting covered endpoints. [Microsoft built-in Sysmon overview](https://learn.microsoft.com/en-us/windows/security/operating-system-security/sysmon/overview), [Microsoft Sysmon event reference](https://learn.microsoft.com/en-us/windows/security/operating-system-security/sysmon/sysmon-events)

## Required telemetry and baseline

Use approved process-creation records with a host alias, event time, process GUID, executable hash and algorithm when collected, and source event reference. Map the software identity through a verified package or binary inventory. Keep the approved host groups, time-limited exceptions, and policy revision in effect when the event occurred. A sanitized review copy can use a package alias and a hash-match verdict.

## Signal logic

1. Confirm the process image maps to a known inference runtime. Keep incomplete or unverified image matches for review.
2. Resolve the host group and applicable approval at the event time. Emit one signal per process instance when the verified runtime falls outside the recorded scope. Keep approval gaps visible for the inventory owner.
3. Use the original event reference and process GUID to collapse duplicate deliveries of the same start. Include the policy revision with each candidate. Microsoft documents the process GUID as a correlation field that remains useful when Windows reuses process IDs. [Microsoft built-in Sysmon overview](https://learn.microsoft.com/en-us/windows/security/operating-system-security/sysmon/overview)

## Synthetic validation

| Observed evidence | Expected outcome |
| --- | --- |
| Verified runtime starts in a host group excluded by the effective policy | Emit a process-start signal. |
| Verified runtime starts under a current development exception | Record the approved start. |
| Runtime identity verified and group approval missing | Leave the approval decision unresolved. |
| Same process start delivered twice | Record one start. |

Confirm the original Event ID 1 and check the relevant inventory and exception records. Approved developer installs and temporary evaluation rollouts can explain an unusual start. Coverage depends on the enrolled endpoints, configured event collection, and verified software inventory. Describe the finding as a process start and use runtime evidence when assessing inference activity.

## References

- [Microsoft built-in Sysmon overview](https://learn.microsoft.com/en-us/windows/security/operating-system-security/sysmon/overview)
- [Microsoft Sysmon events, including Process Create](https://learn.microsoft.com/en-us/windows/security/operating-system-security/sysmon/sysmon-events)
