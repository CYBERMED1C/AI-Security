# Project idea for an agent retry evidence checker

> **TLP:CLEAR**

- **Published** 2026-12-06
- **Last updated** 2026-12-06

Build an offline checker that distinguishes repeated tool failures from duplicate confirmed effects. Use it to test detection rules before applying them to approved telemetry. A client failure can leave a downstream effect uncertain, so the checker evaluates confirmed effects using their own evidence. [AWS guidance on retry side effects](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)

## Safe synthetic inputs

Use local fixture files with invented aliases. One file holds run, action, tool, ordered attempt, relative completion time, and outcome. A second holds workflow scope, action, expected effect count, and any confirmed effect alias. Include a source reference and a coverage flag in each fixture. Use fixture metadata in place of payloads.

## First version

1. Read the fixtures with a small standard-library program. Validate types, group keys, and required fields. Send malformed or conflicting evidence to an unresolved result with a reason.
2. Implement the three-failure rule on the ordered attempt records. Implement the duplicate-effect rule on single-effect actions with verified provider evidence. Deduplicate copied observations before applying either rule. [Tool failure signal](../04-Agentic-AI-Detection/detect-repeated-agent-tool-failures.md), [Duplicate effect signal](../04-Agentic-AI-Detection/detect-duplicate-agent-action-effects.md)
3. Emit one deterministic result per fixture with the rule name, fixture alias, result, and contributing evidence references. Add a regression test that compares every result with the table below.

## Completion check

| Synthetic fixture | Expected result |
| --- | --- |
| Three consecutive errors in 120 seconds | Retry signal |
| A success splits the failures | No signal |
| A duplicate row leaves two unique failed attempts | No signal |
| A missing attempt breaks the failure streak | Unresolved |
| Two distinct effects for one approved single-effect action | Duplicate-effect signal |
| Repeat delivery of the same effect | No signal |
| Two separate approved actions each have one effect | No signal |
| A client error has no downstream completion evidence | Unresolved |

The build is complete when all eight fixture cases match, with exactly two signals and two unresolved results. A second run against the same local inputs should produce byte-identical output.

## References

- [AWS Builders’ Library, timeouts, retries, and backoff](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
