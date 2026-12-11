# Detect tool effects in guardrail-rejected agent runs

> **TLP:CLEAR**

- **Published** 2026-12-11
- **Last updated** 2026-12-11

Did an AI agent change another system during a run whose input check rejected the request? In the OpenAI Python Agents SDK, an *input guardrail* checks a request, and its *tripwire* stops the run when the check fails. The default parallel mode may let the agent use a tool before cancellation, so confirm any effect in trusted execution and target-system records. [OpenAI Agents SDK guardrails](https://openai.github.io/openai-agents-python/guardrails/)

## Required records and baseline

For workflows where rejected input must have **no side effects**, keep an approved list of the affected agents and tool types. Collect a server-owned run reference, workflow version, guardrail mode, input-guardrail tripwire result, trusted tool-execution reference, and any target-system audit reference. The application must record the tripwire outcome even when the SDK raises an exception. OpenAI documents guardrail results and the difference between parallel and blocking checks. [OpenAI guardrails](https://openai.github.io/openai-agents-python/guardrails/), [OpenAI run results](https://openai.github.io/openai-agents-python/results/)

## Repeatable signal

1. Select runs with a confirmed **input** guardrail tripwire. Match tool executions by the server-owned run reference; do not match by a prompt or display name.
2. For each matched, side-effecting tool execution, check the target system's audit record. Alert when a completed change is confirmed in a run whose policy required no side effects. Keep the tripwire, execution, and target references together.
3. Record whether the guardrail used parallel or blocking mode. In parallel mode, a tool might have run **before** the check finished; that is a workflow-design risk, not by itself proof of a bypass. [OpenAI guardrail execution modes](https://openai.github.io/openai-agents-python/guardrails/)

## Made-up example

| Same-run evidence | Interpretation |
| --- | --- |
| Input tripwire; no matching tool execution in complete logs | No effect seen in covered records. |
| Input tripwire; target confirms one write by a matched tool call | Alert and review the workflow's guardrail mode. |
| Input tripwire; tool was proposed but no execution record exists | Effect unresolved; check coverage. |

These examples are synthetic. A read-only tool call, an unrelated earlier run, or a duplicated log delivery can look similar until records are joined. Check the original events before describing impact. This signal needs application-owned guardrail and execution logs plus the target audit trail; SDK traces alone may be incomplete or contain sensitive inputs and outputs. Keep public review notes to sanitized metadata. [OpenAI tracing and sensitive data](https://openai.github.io/openai-agents-python/tracing/)

## References

- [OpenAI Agents SDK guardrails](https://openai.github.io/openai-agents-python/guardrails/)
- [OpenAI Agents SDK results](https://openai.github.io/openai-agents-python/results/)
- [OpenAI Agents SDK tracing](https://openai.github.io/openai-agents-python/tracing/)
