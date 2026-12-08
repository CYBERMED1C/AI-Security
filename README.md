# AI Security — Version 2.0

A practical field guide to hunting with AI and finding, investigating, and detecting rogue and agentic AI activity.

> [!IMPORTANT]
> **TLP:CLEAR** — This public repository uses public sources and synthetic examples. Do not add credentials, private telemetry, or identifying infrastructure details.

## Focus areas

| Section | What belongs here |
| --- | --- |
| [How to Hunt with AI](01-How-to-Hunt-with-AI/) | Use AI to frame defensive hypotheses, review approved telemetry, and verify findings against source events. |
| [Hunting for Rogue AI](02-Hunting-for-Rogue-AI/) | Proactive hunts for unsanctioned AI systems or AI activity outside approved scope. |
| [Hunting for Agentic AI](03-Hunting-for-Agentic-AI/) | Proactive hunts for AI agents, their identities, tool use, and actions across approved telemetry. |
| [Agentic AI Detection](04-Agentic-AI-Detection/) | Repeatable signals and validation methods for agent behavior, tool calls, and permissions. |
| [Rogue AI Detection](05-Rogue-AI-Detection/) | Repeatable signals for unapproved AI activity or approved agents acting outside their assigned scope. |
| [AI Security Project Ideas](06-AI-Security-Project-Ideas/) | Small, buildable projects that support the five focus areas. |

Here, **hunting** means a time-bounded, hypothesis-driven investigation. **Detection** means a repeatable signal or rule with a documented validation path. **Rogue** describes activity without approval or outside approved scope; **agentic** describes AI systems that can take actions through tools or workflows. An entry may relate to more than one area, but it has one home and can link to related work.

## Recent additions

This index covers the current Pacific calendar date and the previous two days. Published dates remain with entries when they move.

### 2026-12-08

- [Scope an AI-assisted Bedrock invocation hunt](01-How-to-Hunt-with-AI/scope-an-ai-assisted-bedrock-invocation-hunt.md)
- [Align Bedrock invocation metrics for a hunt](01-How-to-Hunt-with-AI/align-bedrock-invocation-metric-evidence.md)
- [Corroborate a Bedrock invocation spike with audit evidence](01-How-to-Hunt-with-AI/corroborate-bedrock-invocation-spikes-with-audit-evidence.md)

### 2026-12-07

- [Detect unapproved local inference process starts](05-Rogue-AI-Detection/detect-unapproved-local-inference-processes.md)
- [Detect local inference listeners outside approved scope](05-Rogue-AI-Detection/detect-local-inference-listener-scope.md)
- [Detect completed local inference outside caller scope](05-Rogue-AI-Detection/detect-out-of-scope-local-inference-requests.md)

### 2026-12-06

- [Detect repeated AI-agent tool failures](04-Agentic-AI-Detection/detect-repeated-agent-tool-failures.md)
- [Detect duplicate effects from one AI-agent action](04-Agentic-AI-Detection/detect-duplicate-agent-action-effects.md)
- [Project idea for an agent retry evidence checker](06-AI-Security-Project-Ideas/agent-retry-evidence-checker.md)

## Publishing workflow

The scheduled update runs at 2:00 a.m. Pacific and publishes three distinct entries per date, one verified entry per push. Each date focuses on one of the five hunting or detection areas. About every three days, one of those entries is an implementable project idea in the project ideas section. The idea should connect to the day's focus and include a goal, inputs, build steps, and a clear completion check.

Use public primary sources for factual claims, cite them near the claim, and mark inferences and synthetic examples. Keep hunts and triage read-only, validate source events before describing impact, and use only approved telemetry. Each entry records **Published** and **Last updated** dates in `YYYY-MM-DD` format. The rolling index above retains links for three Pacific calendar dates; older entries stay in their sections.
