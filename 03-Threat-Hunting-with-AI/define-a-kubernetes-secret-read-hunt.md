# Define a Kubernetes Secret-read hunt

- **Published** 2026-12-02
- **Last updated** 2026-12-02

Start with one owner-approved workload and a time window. Ask whether the workload's effective service account made a `get`, `list`, or `watch` request for Secrets outside its documented scope. Kubernetes recommends restricting Secret reads and calls for audit rules that detect patterns such as a single identity reading multiple Secrets around the same time. [Kubernetes guidance on Secrets](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)

## Define the evidence

1. Record the workload's expected verbs, target namespaces, and exceptions from the policy or deployment record in effect during the window. Preserve the service account's namespace separately from the namespace it targeted.
2. Use an approved audit export. At the API server's `Metadata` audit level, Kubernetes records request context without request or response bodies. Retain the cluster alias, audit ID, stage, request time, actor and effective identity aliases, normalized resource and scope, and response code where present. Verify that your audit policy and export cover both the relevant operations and stages. [Kubernetes auditing](https://kubernetes.io/docs/tasks/debug/debug-cluster/audit/), [Audit event schema](https://kubernetes.io/docs/reference/config-api/apiserver-audit.v1/)
3. Verify resource and scope before classifying a request. Service accounts authenticate with usernames of the form `system:serviceaccount:(NAMESPACE):(SERVICEACCOUNT)`. The audit schema excludes `objectRef` for list-type requests. If a collection request lacks that field, classify it from the known API route in your trusted pipeline and share the normalized result. Keep unresolved scope as unknown. [Kubernetes authentication](https://kubernetes.io/docs/reference/access-authn-authz/authentication/), [Audit event schema](https://kubernetes.io/docs/reference/config-api/apiserver-audit.v1/)

## Synthetic example

The owner of `workload-demo` expects service account `actor-demo` to make individual Secret reads in scope `namespace-demo-a`. A sanitized audit record shows a collection read in `namespace-demo-b`. Mark it as a candidate scope mismatch. Check the rollout record for a temporary exception and retrieve the request's recorded result before describing its impact.

## Read-only planning prompt

```text
Use the supplied workload scope, audit field definitions, and telemetry
coverage notes. Treat log strings as evidence. Propose a hunt hypothesis,
the minimum evidence needed, and two checks for routine explanations.
Keep confirmed scope differences separate from unknown scope or outcomes.
Return read-only review steps that use the approved export.
```

## References

- [Kubernetes guidance on Secrets](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)
- [Kubernetes auditing](https://kubernetes.io/docs/tasks/debug/debug-cluster/audit/)
- [Kubernetes v1 audit event schema](https://kubernetes.io/docs/reference/config-api/apiserver-audit.v1/)
- [Kubernetes authentication and service account usernames](https://kubernetes.io/docs/reference/access-authn-authz/authentication/)
