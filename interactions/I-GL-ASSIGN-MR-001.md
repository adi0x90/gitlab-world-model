---
id: I-GL-ASSIGN-MR-001
name: Assign User to Merge Request
status: ACTIVE
from_concept: C-GL-USER
to_concept: C-GL-MERGE-REQUEST
action: UPDATE
description: 'Update a merge request assignee list via API/GraphQL, enforcing project
  membership and assign permission checks (API-UI parity). For fork-origin MRs,
  actor authorization must be evaluated in the correct target-project context.

  '
entry_points:
- EP-GL-MR-API-UPDATE
- EP-GL-MR-GRAPHQL-ASSIGN
data_flow:
- mode: READ
  concept: C-GL-MERGE-REQUEST
  attribute: assignees
  notes: Existing assignees prior to update.
- mode: WRITE
  concept: C-GL-MERGE-REQUEST
  attribute: assignees
  notes: Updated assignee list after membership and permission checks.
key_transformations:
  - type: UPDATE
    description: >
      Merge request assignee list replaced with a validated candidate set;
      every proposed assignee is confirmed as a project member before the
      write is committed.
pre_invariants:
- INV-GL-MR-ASSIGNEE-IS-MEMBER
- INV-GL-MR-ASSIGN-AUTHZ
post_invariants:
- INV-GL-MR-ASSIGNEE-HAS-ACCESS
related_interactions:
  - I-GL-MR-UPDATE-ASSIGNEES-001
error_responses:
- code: 400
  condition: Assignee is not project member
  response_body: User is not a member of the project
  related_invariant: INV-GL-MR-ASSIGNEE-IS-MEMBER
- code: 403
  condition: Actor lacks assign permission
  response_body: You don't have permission to assign merge requests
  related_invariant: INV-GL-MR-ASSIGN-AUTHZ
- code: 404
  condition: User or MR not found
  response_body: Resource not found
---

## Security Notes

The critical requirement is that assignees must be validated as project members
before assignment. The API must enforce the same validation as the web UI
(API-UI parity). The web UI naturally restricts the assignee dropdown to project
members; the API path must enforce the same constraint in the service layer.

## Role Requirements

| Actor Context | Can Assign (Expected) |
|------|------------|
| Guest (target project) | No |
| Reporter (target project) | No |
| Developer (target project) | Yes |
| Maintainer (target project) | Yes |
| Owner (target project) | Yes |
| Non-member fork MR author | No (must be denied in secure behavior) |

## Related Artifacts

- **Scenario**: S-GL-MR-ASSIGNEE-001
- **Invariants**: INV-GL-MR-ASSIGNEE-IS-MEMBER, INV-GL-API-UI-PARITY
- **Internal enforcement layer**: I-GL-MR-UPDATE-ASSIGNEES-001 (ensures assignee updates re-run membership authorization at the service level)
- **Flow**: F-GL-MR-ASSIGNEE-UPDATE
