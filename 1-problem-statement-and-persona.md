# Problem statement and user persona

**IAM Permissions Explorer** | AccuKnox PM Trainee, Step 2 | Adhya Sharma

## Problem statement

In a cloud account, nobody can quickly answer: "who can do what on which resource, and should they?" Access comes from many layers (users, groups, roles, policies, service accounts, Kubernetes RBAC) across more than one cloud. Because the real access is the combination of all of them, people over-grant to avoid breaking things, and unused permissions stay for months. Security teams then answer audit and incident questions by reading raw policy JSON, which is slow and easy to get wrong.

**Goal:** one view where a user can see the effective access of any identity or resource, understand why it exists, and safely remove what is not needed.

## User persona (a working assumption to validate, not research I have run)

**Meera**, cloud security engineer at a mid-size SaaS company on AWS and Azure plus Kubernetes.

- **Goals:** keep access least-privilege, pass audits, answer "can this person or service reach production data?" during an incident.
- **Pain points:** needs several consoles and scripts; policy JSON is hard to read; cannot tell which permissions are really used.
- **Fear:** removing a permission breaks a running service, so she leaves risky access in place.
- **Secondary user:** platform engineer who requests and approves access and wants to know the impact before approving.

## What this means for the design

Meera needs trust before speed: clear answers first, risk ranking second, and changes only with a preview and a human approval. That drives the three wireframe screens.
