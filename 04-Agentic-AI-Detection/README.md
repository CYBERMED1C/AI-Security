# Agentic AI Detection

Repeatable signals for AI agent behavior, including tool calls, permissions, delegated identities, and downstream actions. Each detection entry should specify the required telemetry, baseline, logic, expected benign cases, validation method, and coverage limits.

For a hypothesis-driven investigation, use [Hunting for Agentic AI](../03-Hunting-for-Agentic-AI/).

## Entries

- [Detect repeated AI-agent tool failures](detect-repeated-agent-tool-failures.md)
- [Detect duplicate effects from one AI-agent action](detect-duplicate-agent-action-effects.md)
- [Detect new permissions on an Entra agent identity](detect-new-entra-agent-permissions.md)
- [Detect Security Copilot agent trigger changes](detect-security-copilot-trigger-changes.md)
- [Detect tool effects in guardrail-rejected agent runs](detect-tool-effects-in-guardrail-rejected-runs.md)
