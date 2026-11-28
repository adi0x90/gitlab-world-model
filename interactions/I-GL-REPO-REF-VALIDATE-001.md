---
id: I-GL-REPO-REF-VALIDATE-001
name: Validate Branch or Tag Name Format
from_concept: C-GL-USER
to_concept: C-GL-REPOSITORY
action: READ
description: >
  Before creating a branch or tag, the proposed name is validated for format
  correctness per Git ref naming rules (no path traversal, null bytes, double
  dots, trailing slash, reserved names). Names that could be misinterpreted
  as filesystem paths or shell arguments are rejected.
entry_points:
- EP-GL-REPO-API-BRANCH-CREATE
- EP-GL-REPO-API-TAG-CREATE

data_flow:
- mode: READ
  concept: C-GL-REPOSITORY
  attribute: refs
  notes: Check that a branch or tag with the same name does not already exist.

trust:
  user_input:
    - "branch/tag name from request body (attacker-controlled)"
    - "ref (start point) from request body (branch, tag, or SHA)"
  validation_points:
    - "Name must not contain: null bytes, .., leading/trailing dots or slashes"
    - "Name must not be a reserved path such as HEAD, @{, etc."
    - "Start ref must resolve to an existing commit"

key_transformations:
  - type: STATE_CHANGE
    description: >
      Ref name validated as safe; result passed to branch creation for
      actual ref creation.

pre_invariants:
- INV-GL-USER-AUTHENTICATED
- INV-GL-MR-CREATE-PERMISSION
post_invariants:
- INV-GL-BRANCH-NAME-VALID
related_interactions:
  - I-GL-BRANCH-CREATE-001

error_responses:
- code: 400
  condition: Branch/tag name contains invalid characters
  response_body: "Branch name is invalid"
- code: 400
  condition: Start ref does not exist
  response_body: "Invalid reference name"

status: ACTIVE
---
