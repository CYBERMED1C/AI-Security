# Hunt for computer-use runs outside an approved task

> **TLP:CLEAR**

- **Published** 2026-12-10
- **Last updated** 2026-12-10

For a seven-day review, ask whether a Microsoft Copilot Studio agent used a computer to reach websites or applications outside its assigned task. For agents using the standard harness, the Activity map shows computer-use runs and the websites and applications accessed. Those records show where the agent went, not what data it changed. [Microsoft computer-use monitoring](https://learn.microsoft.com/en-us/microsoft-copilot-studio/monitor-computer-use)

## What to check

1. Record the UTC window, approved agent and task, expected websites or applications, and the logging and retention settings. Microsoft lists seven days as the default advanced-log retention period; confirm the actual setting before assuming the whole window is covered. [Microsoft computer-use monitoring](https://learn.microsoft.com/en-us/microsoft-copilot-studio/monitor-computer-use)
2. Read the agent's run list and Activity map using approved access. Keep sanitized run and agent references, action times, website or application classes, and any human escalation. Avoid copying screenshots, instruction text, machine names, or credentials into the hunt notes. The activity details can contain all of those fields. [Microsoft computer-use activity details](https://learn.microsoft.com/en-us/microsoft-copilot-studio/monitor-computer-use)
3. Compare each visited site or application with the task scope that applied to that run. For an unexplained destination, check the task owner and the target system's audit records before saying the agent read or changed data. A routine redirect or support step may explain the visit.

## Made-up example

| Run | Observed destination | What it means |
| --- | --- | --- |
| Run A | Approved service for the assigned task | Expected path. |
| Run B | Site outside the task's approved list | Review the task record and target audit trail. |
| Run C | Activity records unavailable | Outcome unknown until coverage is checked. |

This method applies to the standard-harness features described by Microsoft. Advanced logging depends on configuration, and transcripts can include screenshots and other sensitive content. Optional Microsoft Purview computer-use audit records use the `CUAOperation` activity term when enabled. [Microsoft computer-use monitoring](https://learn.microsoft.com/en-us/microsoft-copilot-studio/monitor-computer-use)

## References

- [Microsoft Copilot Studio computer-use monitoring](https://learn.microsoft.com/en-us/microsoft-copilot-studio/monitor-computer-use)

