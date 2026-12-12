# AI Security — Version 2.1

Practical guides for investigating AI activity and building useful security alerts.

> [!IMPORTANT]
> **TLP:CLEAR** — This public repository uses public sources and synthetic examples. Do not add credentials, private telemetry, or identifying infrastructure details.

## Start here

- **Investigating something unusual?** Use a hunting section to plan a focused review of approved records.
- **Building an alert?** Use a detection section for a signal you can check repeatedly.
- **Building a tool?** Start with a project idea.

Read an entry's opening and example first. The steps explain what to check; the source links and **References** let you verify the technical details. Examples use made-up data. A suspicious signal is a reason to investigate, not proof that harm occurred.

## Focus areas

| Section | What belongs here |
| --- | --- |
| [How to Hunt with AI](01-How-to-Hunt-with-AI/) | Use AI to plan an investigation, then check its suggestions against the original records. |
| [Hunting for Rogue AI](02-Hunting-for-Rogue-AI/) | Look for AI use that was not approved or went beyond its approval. |
| [Hunting for Agentic AI](03-Hunting-for-Agentic-AI/) | Trace an AI agent's identity, tool use, and actions. |
| [Agentic AI Detection](04-Agentic-AI-Detection/) | Build repeatable alerts for unexpected agent behavior. |
| [Rogue AI Detection](05-Rogue-AI-Detection/) | Build repeatable alerts for AI activity outside approved scope. |
| [AI Security Project Ideas](06-AI-Security-Project-Ideas/) | Build small tools that support the guides above. |

A **hunt** is a focused investigation of past activity. A **detection** is a rule you can run repeatedly. **Rogue** means unapproved or outside approved scope. **Agentic** means an AI system that can take actions through tools or workflows. A topic may fit more than one section; each entry has one home.

## Recent additions

This index covers the current Pacific calendar date and the previous two days. Older entries remain in their sections with their original Published dates.

### 2026-12-12

- [Project idea: cloud AI evidence coverage checker](06-AI-Security-Project-Ideas/cloud-ai-evidence-coverage-checker.md)
- [Detect Foundry model deployments outside approval](05-Rogue-AI-Detection/detect-foundry-model-deployments-outside-approval.md)
- [Detect Bedrock Mantle inference outside approved scope](05-Rogue-AI-Detection/detect-bedrock-mantle-inference-outside-scope.md)

### 2026-12-11

- [Detect tool effects in guardrail-rejected agent runs](04-Agentic-AI-Detection/detect-tool-effects-in-guardrail-rejected-runs.md)
- [Detect Security Copilot agent trigger changes](04-Agentic-AI-Detection/detect-security-copilot-trigger-changes.md)
- [Detect new permissions on an Entra agent identity](04-Agentic-AI-Detection/detect-new-entra-agent-permissions.md)

### 2026-12-10

- [Hunt for unexpected AI-agent handoffs](03-Hunting-for-Agentic-AI/hunt-for-unexpected-agent-handoffs.md)
- [Hunt for agent tool actions after rejected approval](03-Hunting-for-Agentic-AI/hunt-for-tool-actions-after-rejected-approval.md)
- [Hunt for computer-use runs outside an approved task](03-Hunting-for-Agentic-AI/hunt-for-computer-use-outside-approved-task.md)

## Publishing workflow

The scheduled update runs at 2:00 a.m. Pacific and publishes three distinct entries per date, one verified entry per push. Each date focuses on one of the five hunting or detection areas. About every three days, one of those entries is an implementable project idea in the project ideas section. The idea should connect to the day's focus and include a goal, inputs, build steps, and a clear completion check.

Use public primary sources for factual claims, cite them near the claim, and mark inferences and synthetic examples. Keep hunts and triage read-only, validate source events before describing impact, and use only approved telemetry. Each entry records **Published** and **Last updated** dates in `YYYY-MM-DD` format. The rolling index above retains links for three Pacific calendar dates; older entries stay in their sections.

Version 2.1 entries lead with the takeaway, explain necessary terms, use short steps and a small example, and state what the evidence can and cannot show. Include code only when it helps the reader act on the idea, with a plain-language explanation. Keep source links near factual claims and a concise **References** section. Earlier entries remain as published.
