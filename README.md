# AI Security

Field notes, prompts, and references for using AI in security operations and evaluating the security of AI systems.

> [!IMPORTANT]
> **TLP:CLEAR**
>
> All included data was obtained from publicly available sources.

## Recent additions

This list shows additions from the current Pacific calendar date and the previous two days.

### 2026-12-03

- [Define a RAG document-access fixture](02-AI-Pentesting/Control%20Checks/define-rag-document-access-fixtures.md)
- [Verify RAG retrieval, context, and citations](02-AI-Pentesting/Control%20Checks/verify-rag-retrieval-and-citations.md)
- [Check RAG answer reuse after access changes](02-AI-Pentesting/Control%20Checks/check-rag-cache-after-access-changes.md)

### 2026-12-02

- [Define a Kubernetes Secret-read hunt](03-Threat-Hunting-with-AI/define-a-kubernetes-secret-read-hunt.md)
- [Group Kubernetes audit stages by request](03-Threat-Hunting-with-AI/join-kubernetes-audit-stages.md)
- [Validate Kubernetes Secret-read alerts](03-Threat-Hunting-with-AI/validate-kubernetes-secret-read-alerts.md)

### 2026-12-01

- [Baseline expected AI-agent tool use](04-Detecting-Rogue-AI-Agents/baseline-agent-tool-scope.md)
- [Flag out-of-scope AI-agent tool calls](04-Detecting-Rogue-AI-Agents/flag-out-of-scope-tool-calls.md)
- [Corroborate AI-agent tool calls with audit logs](04-Detecting-Rogue-AI-Agents/corroborate-tool-calls-with-audit-logs.md)

## Sections

- [01-AI-in-the-SOC](01-AI-in-the-SOC/ "01 AI in the SOC") covers analyst prompts, AI agent ideas and configurations, public-source research, secret exposure monitoring, and traffic anomaly analysis.
- [02-AI-Pentesting](02-AI-Pentesting/ "02 AI Pentesting") organizes attack categories, prompts for checking security controls, and references for authorized AI security assessments.
- [Threat Hunting with AI](03-Threat-Hunting-with-AI/) covers AI-assisted hunt hypotheses, telemetry review, and evidence validation.
- [Detecting Rogue AI Agents](04-Detecting-Rogue-AI-Agents/) covers detection and triage of unsanctioned agents and agents operating outside their assigned scope.

## Entry format

Each entry lists its **Published** and **Last updated** dates in `YYYY-MM-DD` format and links to the verified public primary sources and supporting resources it uses.

Keep references, practical tips, prompts, and relevant real-world examples in the entry they support. The **Real-World Examples** folders also hold standalone write-ups of public cases.
