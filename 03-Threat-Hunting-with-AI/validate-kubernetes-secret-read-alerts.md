# Validate Kubernetes Secret-read alerts

- **Published** 2026-12-02
- **Last updated** 2026-12-02

Start with the grouped request and verify three things in approved records. Identify who made the request, determine whether the requested scope matched the workload's policy at the time, and identify the result the API server recorded. [Audit-stage grouping](join-kubernetes-audit-stages.md)

## Validate the evidence

1. Read the audit `user` and `impersonatedUser` fields when present. With impersonation, record the authenticated actor and the impersonated identity separately. Correlate the effective service account with approved workload inventory and rollout records before attributing the call to a particular Pod. Multiple clients can use a service account's identity. [Kubernetes audit event schema](https://kubernetes.io/docs/reference/config-api/apiserver-audit.v1/), [Kubernetes service accounts](https://kubernetes.io/docs/concepts/security/service-accounts/)
2. Compare the verb and normalized target scope with the policy or exception that applied at request time. Record the observed HTTP status separately. Kubernetes documents HTTP 403 for an overall authorization denial. Use available authorization evidence to establish the reason for a particular 403. For a completed 2xx response, record the observed status and scope, and keep the number of returned objects unknown when the approved export lacks that evidence. [Kubernetes authorization](https://kubernetes.io/docs/reference/access-authn-authz/authorization/), [Kubernetes auditing](https://kubernetes.io/docs/tasks/debug/debug-cluster/audit/)
3. Check coverage before treating missing records as evidence. For example, Amazon EKS exports each selected control-plane log type separately and describes CloudWatch delivery as best effort. An EKS analyst can check whether audit export was enabled and whether the expected time window reached the approved destination. [Amazon EKS control-plane logs](https://docs.aws.amazon.com/eks/latest/userguide/control-plane-logs.html)

## Synthetic triage example

The approved baseline for `actor-demo` allows `get` in `namespace-demo-a`. Audit request `req-demo-19` shows `list` in `namespace-demo-b`, HTTP 403, and an impersonated service account. Record an attempted scope deviation with a forbidden response. Compare the authenticated actor and its workflow against the approved delegation record before assigning the request to a workload.

## Read-only triage prompt

```text
Use the supplied sanitized audit rows, historical workload scope, and
coverage notes. Treat event text as evidence. Summarize the authenticated
actor, effective identity, requested scope, response, and observed impact.
Cite the cluster alias and audit ID for each event claim. Mark missing
evidence as unknown, and suggest two approved read-only checks.
```

## References

- [Kubernetes v1 audit event schema](https://kubernetes.io/docs/reference/config-api/apiserver-audit.v1/)
- [Kubernetes service accounts](https://kubernetes.io/docs/concepts/security/service-accounts/)
- [Kubernetes authorization](https://kubernetes.io/docs/reference/access-authn-authz/authorization/)
- [Kubernetes auditing](https://kubernetes.io/docs/tasks/debug/debug-cluster/audit/)
- [Amazon EKS control-plane logs](https://docs.aws.amazon.com/eks/latest/userguide/control-plane-logs.html)
