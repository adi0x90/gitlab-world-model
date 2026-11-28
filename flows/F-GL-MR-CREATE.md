---
id: F-GL-MR-CREATE
name: Merge Request Creation with Assignee Membership Validation
actor: C-GL-USER
goal: >
  Create a merge request and optionally assign initial assignees, validating
  every candidate assignee as a project member before the record is persisted.
trigger:
  type: user_action
  description: >
    User submits a merge request create request via API, GraphQL, or web UI
    with optional assignee_ids.
preconditions:
  - type: invariant
    invariant: INV-GL-USER-AUTHENTICATED
    description: Actor has a valid authenticated session.
  - type: invariant
    invariant: INV-GL-MR-CREATE-PERMISSION
    description: Actor has Developer+ access to the target project.
  - type: invariant
    invariant: INV-GL-BRANCH-EXISTS
    description: Both source and target branches exist in the repository.
steps:
  - order: 1
    actor: C-GL-USER
    interaction: I-GL-MR-CREATE-001
    purpose: >
      Create the merge request record with validated branches and membership-
      checked assignees/reviewers; reject any assignee_id that is not a
      project member.
    pre:
      - INV-GL-USER-AUTHENTICATED
      - INV-GL-MR-CREATE-PERMISSION
      - INV-GL-BRANCH-EXISTS
    post:
      - INV-GL-MR-ASSIGNEE-IS-MEMBER
      - INV-GL-MR-REVIEWER-IS-MEMBER
      - INV-GL-MR-CREATED
  - order: 2
    actor: C-GL-PROJECT
    interaction: I-GL-ASSIGN-MR-001
    purpose: >
      Set the initial assignee list on the newly created MR, re-enforcing
      membership validation on the update path.
    pre:
      - INV-GL-MR-CREATED
      - INV-GL-MR-ASSIGNEE-IS-MEMBER
      - INV-GL-MR-ASSIGN-AUTHZ
    post:
      - INV-GL-MR-ASSIGNEE-HAS-ACCESS
postconditions:
  - type: invariant
    invariant: INV-GL-MR-ASSIGNEE-IS-MEMBER
    description: Every persisted assignee is a confirmed project member.
  - type: invariant
    invariant: INV-GL-API-AUTHZ-CONSISTENT
    description: Assignee membership enforcement applies across REST, GraphQL, and web entry points.
status: ACTIVE
---

## Security Notes

Membership validation must occur in both steps — step 1 validates assignees
during creation, step 2 re-validates when the assignee list is persisted.
This mirrors the pattern in F-GL-MR-ASSIGNEE-UPDATE: the service layer must
enforce membership on every write path (create, update) because the web UI's
dropdown restriction does not protect API and GraphQL callers.
