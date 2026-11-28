---
id: I-GL-ARTIFACT-AUTHZ-001
name: Authorize Artifact Download Access
from_concept: C-GL-USER
to_concept: C-GL-ARTIFACT
action: READ
description: >
  Before serving an artifact, the service verifies that the requester has
  sufficient access to the job's pipeline and project. Public pipelines may
  allow unauthenticated artifact access; private projects require at least
  Guest access.
entry_points:
- EP-GL-JOB-API-ARTIFACT-DOWNLOAD

data_flow:
- mode: READ
  concept: C-GL-MEMBERSHIP
  attribute: access_level
  notes: Access level checked against project visibility and pipeline ownership.
- mode: READ
  concept: C-GL-JOB
  attribute: job_id
  notes: Job looked up to establish the owning pipeline and project.
- mode: READ
  concept: C-GL-ARTIFACT
  attribute: artifact_id
  notes: Artifact existence verified before access decision.

trust:
  user_input:
    - "project_id, job_id from URL params"
  validation_points:
    - "Requester access level matches project's minimum threshold for artifact access"
    - "Job and artifact must exist and belong to the specified project (IDOR check)"

key_transformations:
  - type: STATE_CHANGE
    description: >
      Access decision made; download stream initiated only when authorization passes.

pre_invariants:
- INV-GL-REPO-READ-AUTHZ
post_invariants:
- INV-GL-ARTIFACT-ACCESS-AUTHORIZED
related_interactions:
  - I-GL-ARTIFACT-DOWNLOAD-001

error_responses:
- code: 403
  condition: Requester lacks access to the project
  response_body: "Access denied"
- code: 404
  condition: Job or artifact does not exist or belongs to different project
  response_body: "404 Not found"

security_insights:
  red_flags:
    - "IDOR: artifact_id must be validated against the project_id in the URL, not globally"

status: ACTIVE
---
