---
id: I-GL-MR-APPROVE-001
name: Approve Merge Request
from_concept: C-GL-USER
to_concept: C-GL-MERGE-REQUEST
action: UPDATE
description: >
  An eligible reviewer records their approval on a merge request. Approval
  eligibility is determined by the project's approval rules (eligible approvers
  list, minimum count). Self-approval may be restricted by project configuration.
  When the required approval threshold is met, the MR becomes mergeable.
entry_points:
- EP-GL-MR-API-APPROVE
- EP-GL-MR-WEB-UPDATE

data_flow:
- mode: READ
  concept: C-GL-MEMBERSHIP
  attribute: access_level
  notes: Requester must have at least Reporter access and be in the eligible approvers list.
- mode: READ
  concept: C-GL-MERGE-REQUEST
  attribute: approval_rules
  notes: Approval rules determine eligible approvers and minimum approval count.
- mode: WRITE
  concept: C-GL-MERGE-REQUEST
  attribute: approvals
  notes: Approval record added for the authenticated user.

trust:
  user_input:
    - "MR IID and project ID from URL params"
  validation_points:
    - "Requester must be in eligible approvers list or approval rules allow any project member"
    - "Self-approval checked against project configuration"
    - "Approval state validated before marking MR as approved"

key_transformations:
  - type: UPDATE
    description: >
      Approval record added to MR; if approval threshold is now met, MR state
      transitions to approved and becomes eligible for merge.

pre_invariants:
- INV-GL-USER-AUTHENTICATED
- INV-GL-MR-APPROVE-AUTHZ
post_invariants:
- INV-GL-MR-APPROVAL-THRESHOLD

error_responses:
- code: 403
  condition: Requester is not an eligible approver for this MR
  response_body: "You are not allowed to approve this merge request"
- code: 422
  condition: MR is already approved by this user
  response_body: "Merge request is already approved by this user"
- code: 404
  condition: MR does not exist
  response_body: "404 Not found"

security_insights:
  red_flags:
    - "Self-approval bypass: disabling self-approval restriction via API must be checked server-side"
    - "Approval manipulation: approvals must be re-validated when new commits are pushed (approval reset rules)"

status: ACTIVE
---
