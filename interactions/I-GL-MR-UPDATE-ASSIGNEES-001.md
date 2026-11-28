---
id: I-GL-MR-UPDATE-ASSIGNEES-001
name: Update Merge Request Assignees
from_concept: C-GL-MERGE-REQUEST
to_concept: C-GL-USER
action: UPDATE
entry_points:
  - EP-GL-INTERNAL-MR-UPDATE
data_flow:
  - mode: READ
    concept: C-GL-MERGE-REQUEST
    attribute: project_id
    notes: Resolve project scope for assignee authorization.
  - mode: UPDATE
    concept: C-GL-MERGE-REQUEST
    attribute: assignee_ids
    notes: Persist assignee IDs only if each user is a project member.
key_transformations:
  - type: UPDATE
    description: >
      Merge request assignee_ids persisted only after re-running project
      membership authorization on the update path; non-member candidates
      cause the entire update to be rejected.
pre_invariants:
  - INV-GL-ASSIGNEE-PROJECT-MEMBERSHIP-ENFORCED
post_invariants:
  - INV-GL-ASSIGNEE-PROJECT-MEMBERSHIP-ENFORCED
error_responses:
  - code: 403
    condition: At least one proposed assignee is not project member
    response_body: One or more assignees are not project members
    related_invariant: INV-GL-ASSIGNEE-PROJECT-MEMBERSHIP-ENFORCED
status: ACTIVE
description: >
  Ensures merge request assignee updates re-run membership authorization on the
  update path and reject non-member assignee IDs.
---

## Security Notes

This interaction is the intended service-layer control point. In the reproduced
pre-fix topology (fork-origin MR authored by a non-member of target project),
this control was effectively bypassed: assignee mutation returned `200` and
persisted arbitrary assignee IDs. Keep this interaction as the normative design
contract and treat the bypass as an observed violation of it.
