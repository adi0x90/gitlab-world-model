---
id: I-GL-AUTHORIZE-WORKSPACE-CREATE-001
name: Authorize Workspace Creation Request
from_concept: C-GL-USER
to_concept: C-GL-PROJECT
action: ACCESS
entry_points:
  - EP-GL-GQL-WORKSPACE-CREATE
data_flow:
  - mode: READ
    concept: C-GL-USER
    attribute: access_level
    notes: Resolve project-level create_workspace capability.
  - mode: READ
    concept: C-GL-PROJECT
    attribute: root_namespace
    notes: Compare namespace context for downstream checks.
pre_invariants:
  - INV-GL-WORKSPACE-CREATE-AUTHORIZED
post_invariants:
  - INV-GL-WORKSPACE-AGENT-NAMESPACE-MATCH
error_responses:
  - code: 403
    condition: User lacks create_workspace permission for project
    response_body: Access denied
    related_invariant: INV-GL-WORKSPACE-CREATE-AUTHORIZED
status: ACTIVE
description: >
  Confirms the requester is allowed to create a workspace before any devfile
  processing runs.
---

