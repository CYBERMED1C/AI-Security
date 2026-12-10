# Hunt for agent tool actions after rejected approval

> **TLP:CLEAR**

- **Published** 2026-12-10
- **Last updated** 2026-12-10

In a seven-day review, ask whether a sensitive AI-agent tool actually ran after a reviewer rejected that specific call. The OpenAI Python Agents SDK pauses calls that need human approval and lets the application approve or reject each pending call before resuming. A proposed call or a trace span alone does not prove that a tool executed. [OpenAI human-in-the-loop flow](https://openai.github.io/openai-agents-python/human_in_the_loop/), [OpenAI tracing](https://openai.github.io/openai-agents-python/tracing/)

## What to check

1. Confirm the application's approval rule and the approved, server-owned decision records cover the window. For each rejected call, keep a sanitized run reference, tool name, call ID, decision time, and source reference. The SDK identifies per-call decisions by call ID. [OpenAI approval flow](https://openai.github.io/openai-agents-python/human_in_the_loop/)
2. Search approved tool-execution records for that call and then check the target system's audit record for any completed effect. A rejection message in the agent trace is not evidence that the tool ran. [OpenAI trace behavior for rejected calls](https://openai.github.io/openai-agents-python/tracing/)
3. If records appear to conflict, check run resumption, approval policy, and any persisted approval for the same tool. The SDK supports persistent “always approve” decisions, but an explicit rejection for one call takes precedence for that call. [OpenAI approval decision scope](https://openai.github.io/openai-agents-python/human_in_the_loop/)

## Made-up example

| Evidence | What it means | Next check |
| --- | --- | --- |
| Call A was rejected; complete execution logs show no action. | Expected pause and rejection. | Keep the decision and coverage references. |
| Call B was rejected; a matching target action completed. | Possible approval failure. | Verify identifiers and the original decision and action records. |
| Call C was rejected; only a trace span appears. | Execution is unresolved. | Look for a trusted execution or target record. |

This hunt needs application-owned decision and execution records. If either is missing, report a coverage gap. Keep serialized run state and tool arguments out of the review copy; the SDK warns that stored run state contains pending calls and approval decisions. [OpenAI long-running approval guidance](https://openai.github.io/openai-agents-python/human_in_the_loop/)

## References

- [OpenAI Agents SDK human-in-the-loop flow](https://openai.github.io/openai-agents-python/human_in_the_loop/)
- [OpenAI Agents SDK tracing](https://openai.github.io/openai-agents-python/tracing/)

