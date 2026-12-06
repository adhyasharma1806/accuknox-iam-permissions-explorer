# Bonus: development action items for the dev team

Topics to discuss with engineering, not commitments.

## Questions to settle first

- **Scope:** which clouds and identity types in v1 (AWS IAM, Azure RBAC, GCP IAM, Kubernetes RBAC)? Proposal: one cloud plus Kubernetes first.
- **Data access:** what read-only permissions and log sources (for example cloud audit logs) are needed, and how far back? Is 90 days of usage data realistic?
- **Core correctness:** can we compute effective permissions correctly (policy evaluation, inheritance, deny rules, conditions)? Reuse a cloud policy simulator where one exists, or build our own?

## Action items

1. **Data model and ingestion:** an identity, permission and resource graph with a refresh pipeline. Define the data freshness target and what happens when data is stale.
2. **Effective-permission engine:** output includes the "why" path. Test against known cases and compare with the cloud's own simulator.
3. **Usage signal:** last-used data per permission. Some services do not report usage, so mark them "unknown", not "unused".
4. **Risk rules:** severity rules for wildcard admin, public or cross-account access and dormant identities. Make them configurable.
5. **Right-sizing and safe apply:** generate smaller policies from observed use, produce a diff, support dry-run. Rollback is one click and every change is audited.
6. **Approval workflow and access control:** named approver, ticket and Slack hooks, and role-based access to the tool itself.
7. **Scale:** accounts with tens of thousands of identities; pagination and search latency.
8. **Instrumentation:** acceptance rate of suggestions, rollbacks, query time and data lag, with dashboards from day one, to measure the success metrics.

## Open risks

Cross-cloud policy semantics differ and can produce wrong "effective" answers; noisy suggestions can erode trust. Mitigation: ship read-only visibility first, label confidence, keep human approval on every change.
