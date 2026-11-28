---
id: I-GL-MR-ASSIGN-USER-001
name: Assign User to Merge Request
from_concept: C-GL-USER
to_concept: C-GL-MERGE-REQUEST
action: UPDATE
description: >
  An actor with MR update capability assigns a user to a merge request as
  assignee or reviewer. In fork-origin MRs, actor eligibility may come from
  MR-author update rules rather than target-project membership. The assigned
  user must still be validated as a target-project member before persistence.
entry_points:
- EP-GL-MR-API-CREATE
- EP-GL-MR-API-UPDATE
- EP-GL-MR-GRAPHQL-UPDATE
- EP-GL-MR-WEB-ASSIGN
data_flow:
- mode: READ
  concept: C-GL-MERGE-REQUEST
  attribute: project_id
  notes: Resolve project scope for assignee authorization.
- mode: READ
  concept: C-GL-USER
  attribute: actor_user_id
  notes: Authenticated actor initiating the assignment.
- mode: READ
  concept: C-GL-USER
  attribute: assignee_ids
  notes: Candidate assignee IDs from request body. Attacker-controlled input requiring validation.
- mode: READ
  concept: C-GL-MEMBERSHIP
  attribute: access_level
  notes: Verify EACH candidate assignee is a project member.
- mode: WRITE
  concept: C-GL-MERGE-REQUEST
  attribute: assignee_ids
  notes: Persist validated assignee IDs on merge request.
trust:
  user_input:
    - "assignee_ids from request body"
    - "project_id from URL params"
    - "mr_iid from URL params"
  validation_points:
    - "Service-layer membership check for each assignee_id"
    - "Actor authorization check for MR update permission"
key_transformations:
  - type: UPDATE
    description: >
      Validated assignee IDs written to the merge request after per-candidate
      membership verification; the write is rejected if any candidate is not
      a project member, ensuring the persisted set is membership-clean.
pre_invariants:
- INV-GL-USER-AUTHENTICATED
- INV-GL-MR-UPDATE-PERMISSION
- INV-GL-USER-EXISTS
post_invariants:
- INV-GL-MR-ASSIGNEE-IS-MEMBER
- INV-GL-MEMBERSHIP-REQUIRED
- INV-GL-API-AUTHZ-CONSISTENT
error_responses:
- code: 400
  condition: assignee_ids contains invalid user ID
  response_body: "Invalid user ID: {id}"
- code: 400
  condition: Assignee is not a project member
  response_body: "User {id} is not a member of the project"
  related_invariant: INV-GL-MR-ASSIGNEE-IS-MEMBER
- code: 403
  condition: Actor cannot modify MR
  response_body: "Access denied"
  related_invariant: INV-GL-MR-UPDATE-PERMISSION
- code: 404
  condition: MR not found
  response_body: "Merge request not found"
security_insights:
  red_flags:
    - "IDOR if assignee_ids not validated against project membership"
    - "API accepted any valid user ID while web UI restricted to project members"
    - "Fork-origin MR author (non-member of target project) can become a privileged mutation actor if checks are split across scopes"
  assumptions:
    - "All entry points (REST, GraphQL, Web) route through the same service-layer validation"
  gaps:
    - "Deprecated assignee_id (singular) parameter must also be validated"
status: ACTIVE
---

## Security Notes

The vulnerability pattern: the API did not validate that `assignee_ids` referred
to project members before persisting the assignment. The web UI prevented this
by only showing a dropdown of project members, but the API accepted any valid
user ID — an API-UI parity gap.

The fix must: (1) query C-GL-MEMBERSHIP for each assignee_id, (2) reject the
request if ANY assignee is not a member, (3) apply the same validation for both
`assignee_id` (deprecated) and `assignee_ids` parameters, (4) validate in
GraphQL mutations as well as REST API. Defense pattern: validate at the service
layer (not just controller) so all entry points are protected.
