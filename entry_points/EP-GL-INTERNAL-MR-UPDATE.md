---
id: EP-GL-INTERNAL-MR-UPDATE
title: Internal Merge Request Update
owner_concept: C-GL-MERGE-REQUEST
method: Event
path: MergeRequests::UpdateService.execute
action: UPDATE
auth_required: true
parameters:
  - name: project_id
    type: string
    required: true
  - name: merge_request_iid
    type: string
    required: true
  - name: assignee_ids
    type: array
    required: false
attacker_controlled_inputs:
  - assignee_ids
governed_by_invariants:
  - INV-GL-ASSIGNEE-PROJECT-MEMBERSHIP-ENFORCED
status: ACTIVE
---
