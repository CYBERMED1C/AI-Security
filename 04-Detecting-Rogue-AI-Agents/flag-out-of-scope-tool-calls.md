# Flag out-of-scope AI-agent tool calls

- **Published** 2026-12-01
- **Last updated** 2026-12-01

Compare tool decisions with the approved policy revision recorded for each call. This operationalizes the policy-violation monitoring recommended by OWASP's 2026 ASI02 guidance. The example assumes a complete allow list for each known workflow and policy revision. [OWASP ASI02 guidance](https://genai.owasp.org/agentic-applications-2026/asi02-tool-misuse-and-exploitation/#prevention-and-mitigation-guidelines), [Tool-use baseline](baseline-agent-tool-scope.md)

## Run the synthetic comparison

This SQLite example uses six synthetic events and a read-only query. A row in `snapshots` means the workflow's allow list for that revision is complete. A missing snapshot or incomplete event gets its own triage signal. [SQLite WITH clause](https://www.sqlite.org/lang_with.html), [SQLite SELECT](https://www.sqlite.org/lang_select.html)

```sql
WITH
  snapshots(workflow, revision) AS (
    VALUES ('case_triage', 'rev-3')
  ),
  allowed(workflow, revision, tool, operation, resource_class) AS (
    VALUES ('case_triage', 'rev-3', 'case_store', 'read', 'triage_record')
  ),
  events(id, workflow, revision, tool, operation, resource_class, decision) AS (
    VALUES
      ('demo-01', 'case_triage', 'rev-3', 'case_store', 'read', 'triage_record', 'allow'),
      ('demo-02', 'case_triage', 'rev-3', 'case_store', 'read', 'restricted_record', 'allow'),
      ('demo-03', 'case_triage', 'rev-3', 'case_store', 'read', 'restricted_record', 'deny'),
      ('demo-04', 'case_triage', 'rev-2', 'case_store', 'read', 'triage_record', 'allow'),
      ('demo-05', 'case_triage', 'rev-3', 'case_store', 'read', NULL, 'allow'),
      ('demo-06', 'case_triage', 'rev-3', 'case_store', 'read', 'triage_record', 'deny')
  )
SELECT
  e.id,
  CASE
    WHEN s.revision IS NULL OR e.tool IS NULL OR e.operation IS NULL
      OR e.resource_class IS NULL OR COALESCE(e.decision, '') NOT IN ('allow', 'deny')
      THEN 'missing_context'
    WHEN a.revision IS NULL AND e.decision = 'allow' THEN 'outside_scope_allowed'
    WHEN a.revision IS NULL THEN 'outside_scope_denied'
    WHEN e.decision = 'deny' THEN 'in_scope_denied'
    ELSE 'matches_baseline'
  END AS signal
FROM events AS e
LEFT JOIN snapshots AS s
  ON s.workflow = e.workflow AND s.revision = e.revision
LEFT JOIN allowed AS a
  ON a.workflow = e.workflow AND a.revision = e.revision
  AND a.tool = e.tool AND a.operation = e.operation
  AND a.resource_class = e.resource_class
ORDER BY e.id;
```

| Event | Expected signal | What to check |
| --- | --- | --- |
| `demo-01` | `matches_baseline` | The recorded rule and decision agree. |
| `demo-02` | `outside_scope_allowed` | Confirm the policy revision and whether the call reached the provider. |
| `demo-03` | `outside_scope_denied` | Review the attempted scope and the recorded denial. |
| `demo-04`, `demo-05` | `missing_context` | Retrieve the historical snapshot or the missing resource class. |
| `demo-06` | `in_scope_denied` | Check additional conditions, such as an approval or time restriction. |

For a real deployment, deduplicate policy keys and map operation and resource class from the recorded gateway decision. Keep integrity and coverage checks separate from alert counts. Prioritize allowed calls outside recorded scope for provider-side corroboration.

## References

- [OWASP Top 10 for Agentic Applications 2026, ASI02](https://genai.owasp.org/agentic-applications-2026/asi02-tool-misuse-and-exploitation/#prevention-and-mitigation-guidelines)
- [SQLite WITH clause](https://www.sqlite.org/lang_with.html)
- [SQLite SELECT](https://www.sqlite.org/lang_select.html)
