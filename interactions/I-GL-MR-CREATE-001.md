---
id: I-GL-MR-CREATE-001
name: User Creates Merge Request
from_concept: C-GL-USER
to_concept: C-GL-MERGE-REQUEST
action: CREATE
description: >
  An authenticated user creates a new merge request from a source project into
  a target project. In fork topology, the actor may be a source-project member
  but not a target-project member. Optional assignees/reviewers must still be
  validated against target-project membership before persistence.
entry_points:
- EP-GL-MR-API-CREATE
- EP-GL-MR-GRAPHQL-CREATE
- EP-GL-MR-WEB-CREATE
data_flow:
- mode: READ
  concept: C-GL-MERGE-REQUEST
  attribute: target_project_id
  notes: Resolve target project scope from URL params.
- mode: READ
  concept: C-GL-MERGE-REQUEST
  attribute: source_project_id
  notes: Resolve source project scope for MR author permission check.
- mode: READ
  concept: C-GL-REPOSITORY
  attribute: source_branch
  notes: Verify source branch exists.
- mode: READ
  concept: C-GL-REPOSITORY
  attribute: target_branch
  notes: Verify target branch exists.
- mode: READ
  concept: C-GL-MEMBERSHIP
  attribute: access_level
  notes: Validate each assignee_id and reviewer_id is a project member.
- mode: CREATE
  concept: C-GL-MERGE-REQUEST
  attribute: merge_request
  notes: Persist MR with title, description, source/target branches, validated assignees/reviewers.
trust:
  user_input:
    - "source_branch from request body"
    - "target_branch from request body"
    - "title from request body"
    - "description from request body"
    - "assignee_ids from request body (optional, high sensitivity)"
    - "reviewer_ids from request body (optional, high sensitivity)"
  validation_points:
    - "Service-layer membership check for each assignee_id"
    - "Service-layer membership check for each reviewer_id"
    - "Branch existence validation"
    - "Actor authorization for MR creation in source project scope"
key_transformations:
  - type: CREATE
    description: >
      Merge request record persisted with title, branches, and validated
      assignees/reviewers; each candidate assignee and reviewer is confirmed
      as a project member before the record is written.
pre_invariants:
- INV-GL-USER-AUTHENTICATED
- INV-GL-MR-CREATE-PERMISSION
- INV-GL-BRANCH-EXISTS
post_invariants:
- INV-GL-MR-ASSIGNEE-IS-MEMBER
- INV-GL-MR-REVIEWER-IS-MEMBER
- INV-GL-MR-CREATED
- INV-GL-API-AUTHZ-CONSISTENT
error_responses:
- code: 400
  condition: Missing required fields (title, source_branch, target_branch)
  response_body: "Missing required field: {field}"
- code: 400
  condition: Assignee is not a project member
  response_body: "User {id} is not a member of this project"
  related_invariant: INV-GL-MR-ASSIGNEE-IS-MEMBER
- code: 400
  condition: Branch does not exist
  response_body: "Branch {name} does not exist"
  related_invariant: INV-GL-BRANCH-EXISTS
- code: 403
  condition: Actor cannot create MR in project
  response_body: "Access denied"
  related_invariant: INV-GL-MR-CREATE-PERMISSION
- code: 409
  condition: MR already exists for source/target branch pair
  response_body: "Merge request already exists"
security_insights:
  red_flags:
    - "API accepts any user ID for assignees while web UI restricts to project members"
    - "Both assignee_id (deprecated singular) and assignee_ids must be validated"
  assumptions:
    - "All entry points (REST, GraphQL, Web) route through same service-layer validation"
status: ACTIVE
---

## Security Notes

Even during MR creation (not just update), assignees and reviewers must be
validated as project members. The API-UI parity gap pattern:

1. **Web UI**: Safe because dropdown only shows project members
2. **REST API**: Accepts any valid user ID without membership check
3. **GraphQL**: Also vulnerable if not validated at service layer

Validate at the service layer so all entry points are protected. Both deprecated
`assignee_id` (singular) and `assignee_ids` (plural) parameters must be
validated.
