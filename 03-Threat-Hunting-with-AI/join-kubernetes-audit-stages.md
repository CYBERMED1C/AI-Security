# Group Kubernetes audit stages by request

- **Published** 2026-12-02
- **Last updated** 2026-12-02

Count requests by cluster and `auditID`. Kubernetes can emit several audit events per request and allows the audit policy to omit stages. A `ResponseStarted` event for a long-running request such as a watch marks the point after response headers and before the body. Use `ResponseComplete` for a recorded terminal HTTP status when the code is available. [Kubernetes auditing](https://kubernetes.io/docs/tasks/debug/debug-cluster/audit/), [Audit event schema](https://kubernetes.io/docs/reference/config-api/apiserver-audit.v1/), [Hunt scope](define-a-kubernetes-secret-read-hunt.md)

## Synthetic SQLite example

The fixture uses two cluster aliases and preclassified Secret requests by service accounts. Group the approved audit export the same way once resource and identity are verified. This read-only query keeps incomplete and conflicting outcomes visible. [SQLite WITH clause](https://www.sqlite.org/lang_with.html), [SQLite aggregate functions](https://www.sqlite.org/lang_aggfunc.html), [SQLite SELECT](https://www.sqlite.org/lang_select.html)

```sql
WITH events(cluster, audit_id, stage, status_code) AS (
  VALUES
    ('demo-a', 'req-01', 'RequestReceived', NULL),
    ('demo-a', 'req-01', 'ResponseComplete', 200),
    ('demo-a', 'req-01', 'ResponseComplete', 200),
    ('demo-b', 'req-01', 'ResponseComplete', 403),
    ('demo-a', 'req-02', 'ResponseStarted', 200),
    ('demo-a', 'req-03', 'RequestReceived', NULL),
    ('demo-a', 'req-04', 'ResponseComplete', NULL),
    ('demo-a', 'req-05', 'ResponseComplete', 200),
    ('demo-a', 'req-05', 'ResponseComplete', 403),
    ('demo-a', 'req-06', 'Panic', NULL)
),
requests AS (
  SELECT cluster, audit_id,
    MAX(CASE WHEN stage = 'ResponseComplete' THEN 1 ELSE 0 END) AS completed,
    MAX(CASE WHEN stage = 'ResponseStarted' THEN 1 ELSE 0 END) AS started,
    MAX(CASE WHEN stage = 'Panic' THEN 1 ELSE 0 END) AS panicked,
    COUNT(DISTINCT CASE WHEN stage = 'ResponseComplete' THEN status_code END) AS codes,
    MAX(CASE WHEN stage = 'ResponseComplete' THEN status_code END) AS final_code
  FROM events
  GROUP BY cluster, audit_id
)
SELECT cluster, audit_id,
  CASE
    WHEN panicked = 1 THEN 'panic_recorded'
    WHEN codes > 1 THEN 'conflicting_completion_codes'
    WHEN final_code = 403 THEN 'forbidden'
    WHEN final_code BETWEEN 200 AND 299 THEN 'completed_2xx'
    WHEN final_code IS NOT NULL THEN 'completed_other_status'
    WHEN completed = 1 THEN 'completion_without_status'
    WHEN started = 1 THEN 'response_started'
    ELSE 'request_seen'
  END AS outcome
FROM requests
ORDER BY cluster, audit_id;
```

| Cluster | Audit ID | Expected outcome |
| --- | --- | --- |
| `demo-a` | `req-01` | `completed_2xx` |
| `demo-a` | `req-02` | `response_started` |
| `demo-a` | `req-03` | `request_seen` |
| `demo-a` | `req-04` | `completion_without_status` |
| `demo-a` | `req-05` | `conflicting_completion_codes` |
| `demo-a` | `req-06` | `panic_recorded` |
| `demo-b` | `req-01` | `forbidden` |

For a production review, keep references to the contributing audit events. Verify the configured stages and collection delay for incomplete requests. Inspect the original approved records for conflicting codes before assigning an outcome.

## References

- [Kubernetes audit stages and policy](https://kubernetes.io/docs/tasks/debug/debug-cluster/audit/)
- [Kubernetes v1 audit event schema](https://kubernetes.io/docs/reference/config-api/apiserver-audit.v1/)
- [SQLite WITH clause](https://www.sqlite.org/lang_with.html)
- [SQLite built-in aggregate functions](https://www.sqlite.org/lang_aggfunc.html)
- [SQLite SELECT](https://www.sqlite.org/lang_select.html)
