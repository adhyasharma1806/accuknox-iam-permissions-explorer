# Write-up: features, prioritization, success metrics

## Proposed solution, in three screens

- **Screen 1, Search and risk list:** search an identity or resource; see effective permissions in plain words, with a risk list ranked by severity.
- **Screen 2, Identity detail with the "why" path:** for one identity, show each permission and the chain that grants it (group, role, policy, inherited), with used or unused in the last 90 days.
- **Screen 3, Right-size, diff and dry-run:** suggest a smaller permission set based on actual use, show a before/after diff, let the user dry-run it, then send for approval.

## Features and prioritization

- **P0, must have:** effective-permission search with the "why" path. Everything else depends on users trusting this answer.
- **P0:** risk flags (wildcard admin, public or cross-account access, dormant identities, permissions unused for 90 days) and a ranked list.
- **P1:** usage-based right-sizing with diff, dry-run and a named human approval before any change applies.
- **P2, later:** compare two identities, change history, auditor export, ticket and Slack hooks.

Why this order: visibility first, then prioritization, then action. Automatic removal is not in v1: a wrong cut can take a service down and lose the user's trust. I took the same lesson from my Deloitte capstone on an AI governance platform: a system should earn more authority only as its accuracy is proven, and a human signs off on increases.

## Success metrics

- **North star:** share of flagged high-risk over-privileged identities fixed within 30 days.
- **Usage and value:** median time to answer "who can access X?"; weekly active investigators; permissions removed per account per month.
- **Quality and guardrails:** share of suggestions accepted (precision); rollbacks or access-breakage incidents after a change (aim: near zero); data freshness lag.

Targets should be set after a baseline with a few design-partner customers. No numbers are assumed.

## Assumptions and risks

Assumes audit and usage logs are available for 90 days and customers accept read-only access first. Risks: incomplete cross-cloud policy semantics and noisy suggestions. Next step: interview 5 to 6 security engineers and test the diff and dry-run flow on a sandbox account.
