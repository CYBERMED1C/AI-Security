# Project idea: Agent tool-scope drift detector

- **Published** 2026-12-03
- **Last updated** 2026-12-03

## Goal

Build a read-only prototype that compares an AI agent's tool calls with the approved policy revision that applied when each call occurred. Produce a short review queue that separates out-of-scope attempts, out-of-scope allowed calls, and missing evidence.

## Safe inputs

Use synthetic policy rows and tool-call events. Each event needs an event ID, workflow, policy revision, tool, operation, resource class, decision, and timestamp. Add an optional sanitized provider request ID for corroboration. Keep prompts, tool arguments, secrets, and raw results out of the prototype.

## First version

1. Load a complete synthetic allow list for each workflow and revision.
2. Classify every event as in scope, outside scope and denied, outside scope and allowed, or missing context. Preserve the event ID and policy revision in the output.
3. Add a review field for any available provider audit match. Keep an unmatched call as unconfirmed rather than inferring that an action completed.
4. Export a small Markdown or CSV review queue with the next read-only check for each candidate.

## Completion check

Create fixtures for an approved call, an out-of-scope denial, an out-of-scope allowed call, and a missing policy revision. The prototype must place each in the expected category and must leave provider impact unknown without a matching audit result.

The existing [tool-use baseline](../05-Rogue-AI-Detection/baseline-agent-tool-scope.md), [scope comparison](../05-Rogue-AI-Detection/flag-out-of-scope-tool-calls.md), and [audit corroboration guide](../05-Rogue-AI-Detection/corroborate-tool-calls-with-audit-logs.md) provide a starting point.
