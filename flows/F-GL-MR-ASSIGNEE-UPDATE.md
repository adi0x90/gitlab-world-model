---
id: F-GL-MR-ASSIGNEE-UPDATE
name: Merge Request Assignee Update Authorization
actor: C-GL-USER
goal: Prevent non-members from being assigned on merge request update, including fork-origin MR topologies.
trigger:
  type: user_action
  description: User submits merge request assignee update via API, GraphQL, or web UI (including cross-project fork MR context).
preconditions:
  - type: invariant
    invariant: INV-GL-USER-AUTHENTICATED
    description: Actor has valid session.
  - type: invariant
    invariant: INV-GL-MR-UPDATE-PERMISSION
    description: Actor can modify MR in project.
steps:
  - order: 1
    actor: C-GL-USER
    interaction: I-GL-MR-ASSIGN-USER-001
    purpose: Validate request context — actor auth, MR existence, and update authorization bound to target-project policy.
    post:
      - INV-GL-USER-AUTHENTICATED
      - INV-GL-MR-UPDATE-PERMISSION
  - order: 2
    actor: C-GL-PROJECT
    interaction: I-GL-MEMBERSHIP-CHECK-001
    purpose: Verify EACH candidate assignee is a project member.
    pre:
      - INV-GL-PROJECT-EXISTS
      - INV-GL-USER-EXISTS
    post:
      - INV-GL-MEMBERSHIP-ACCURATE
  - order: 3
    actor: C-GL-PROJECT
    interaction: I-GL-MR-UPDATE-ASSIGNEES-001
    purpose: Persist validated assignee set only after membership confirmed.
    pre:
      - INV-GL-ASSIGNEE-PROJECT-MEMBERSHIP-ENFORCED
    post:
      - INV-GL-ASSIGNEE-PROJECT-MEMBERSHIP-ENFORCED
postconditions:
  - type: invariant
    invariant: INV-GL-ASSIGNEE-PROJECT-MEMBERSHIP-ENFORCED
    description: Persisted assignee set remains project-member only.
  - type: invariant
    invariant: INV-GL-API-AUTHZ-CONSISTENT
    description: Same membership enforcement across all entry points.
status: ACTIVE
---

## Security Notes

In vulnerable pre-fix behavior, fork-origin MR authors who were not members of
the target project could still drive this flow and persist assignee mutation.
That observed path is a violation of this flow's step-2/step-3 preconditions.
