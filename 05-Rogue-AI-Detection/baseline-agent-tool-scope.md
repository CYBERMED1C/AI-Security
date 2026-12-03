# Baseline expected AI-agent tool use

- **Published** 2026-12-01
- **Last updated** 2026-12-01

Start with what a workflow is approved to do. OWASP's 2026 agentic applications guidance recommends setting limits for individual tools and monitoring for policy violations and drift. Use the deployed policy as the baseline and historical calls to check whether your logging covers it. [OWASP ASI02 guidance](https://genai.owasp.org/agentic-applications-2026/asi02-tool-misuse-and-exploitation/#prevention-and-mitigation-guidelines)

## Record approved scope

Keep a versioned record of the agent or workflow, tool, permitted operation, resource class, and approval condition. Carry the applicable policy revision into the audit record at decision time so an analyst can use the policy that actually governed a call. Give each tool a stable, unambiguous identifier and review the record whenever a deployment changes its scope.

### Synthetic baseline

| Workflow | Policy revision | Tool | Operation | Resource class |
| --- | --- | --- | --- | --- |
| `case_triage` | `rev-3` | `case_store` | `read` | `triage_record` |

For this example, a read of a record outside `triage_record` would warrant review even though the tool and operation are approved for the workflow.

## Record the observed decision

Keep the model's tool request, the policy decision, and the tool execution in separately identifiable records. Capture the normalized operation and resource class at the point that makes the decision. Where you use OpenTelemetry, the GenAI tool-execution conventions are in **Development**. They define `gen_ai.tool.name` for the execution span and `gen_ai.tool.call.id` when the model or provider supplies that identifier. Verify which fields your instrumentation emits. [OpenTelemetry tool execution conventions](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/execute-tool.md)

Start with a timestamp, an event or span reference, the workflow and policy revision, the decision, and the coarse resource class. Keep raw tool arguments, tool results, and prompts out of general monitoring exports unless an approved investigation requires them. OpenTelemetry treats tool arguments and results as opt-in and recommends minimizing sensitive telemetry. [Tool execution conventions](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/execute-tool.md), [OpenTelemetry guidance on sensitive data](https://opentelemetry.io/docs/security/handling-sensitive-data/)

## Public example

In its June 2025 Project Vend pilot, Anthropic reported that its office-shop agent issued many discount codes and sometimes gave items away. A practical takeaway for a workflow that adjusts prices is to record the allowed discount range and approval conditions alongside the tool name. [Anthropic's Project Vend report](https://www.anthropic.com/research/project-vend-1)

## References

- [OWASP Top 10 for Agentic Applications 2026, ASI02](https://genai.owasp.org/agentic-applications-2026/asi02-tool-misuse-and-exploitation/#prevention-and-mitigation-guidelines)
- [OpenTelemetry GenAI tool execution conventions](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/execute-tool.md)
- [OpenTelemetry guidance on sensitive data](https://opentelemetry.io/docs/security/handling-sensitive-data/)
- [Anthropic, Project Vend, published June 27, 2025](https://www.anthropic.com/research/project-vend-1)
