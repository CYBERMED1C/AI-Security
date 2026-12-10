# Hunt for unexpected AI-agent handoffs

> **TLP:CLEAR**

- **Published** 2026-12-10
- **Last updated** 2026-12-10

During a seven-day review, ask whether an AI agent transferred work to another agent outside the approved workflow. In the OpenAI Python Agents SDK, a *handoff* transfers a conversation to a named agent, and tracing records handoff events. An unexpected transfer is a lead to investigate; it does not show that the receiving agent took an action. [OpenAI handoffs](https://openai.github.io/openai-agents-python/handoffs/), [OpenAI tracing](https://openai.github.io/openai-agents-python/tracing/)

## What to check

1. Record the UTC window, workflow version, permitted sender-to-receiver pairs, and which runs have tracing. Review only approved trace metadata: run reference, handoff time, sending agent, receiving agent, and source span reference. The SDK records handoff spans within a run trace. [OpenAI tracing](https://openai.github.io/openai-agents-python/tracing/)
2. Compare each observed pair with the route allowed by the workflow version active at that time. Check the application's configuration when an agent was renamed or a handoff was enabled only for some runs. The SDK supports enabling or disabling a handoff at runtime. [OpenAI handoffs](https://openai.github.io/openai-agents-python/handoffs/)
3. For a pair outside the approved route, inspect the source run and any receiving-agent tool or target-system audit records before describing an effect. Keep the handoff and follow-on event references together.

## Made-up example

| Observed handoff | Approved route | What it means |
| --- | --- | --- |
| Triage agent → Billing agent | Yes | Expected transfer. |
| Triage agent → Refund agent | No | Review the workflow version and receiving agent's actions. |
| Triage agent → renamed agent | Unclear | Resolve the name mapping before classifying it. |

Tracing can be disabled and is unavailable to organizations using OpenAI's API Zero Data Retention policy. Trace payloads may contain sensitive inputs or outputs, so keep the public review copy to sanitized metadata. A missing trace or a handoff alone cannot establish what the next agent did. [OpenAI tracing and sensitive-data controls](https://openai.github.io/openai-agents-python/tracing/)

## References

- [OpenAI Agents SDK handoffs](https://openai.github.io/openai-agents-python/handoffs/)
- [OpenAI Agents SDK tracing](https://openai.github.io/openai-agents-python/tracing/)

