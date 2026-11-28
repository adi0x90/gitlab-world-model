---
id: I-GL-BRANCH-CREATE-001
name: Create Git Branch
from_concept: C-GL-USER
to_concept: C-GL-BRANCH
action: CREATE
description: >
  Creates a new branch pointing at the specified start ref. The branch name
  must have already been validated (I-GL-REPO-REF-VALIDATE-001). Protected
  branch rules are checked to prevent creation of branches that would bypass
  merge approval requirements.
entry_points:
- EP-GL-REPO-API-BRANCH-CREATE

data_flow:
- mode: READ
  concept: C-GL-MEMBERSHIP
  attribute: access_level
  notes: Requires Developer+ access to create branches.
- mode: READ
  concept: C-GL-COMMIT
  attribute: sha
  notes: Start point SHA resolved and verified as reachable.
- mode: CREATE
  concept: C-GL-BRANCH
  attribute: ref_entry
  notes: New branch ref written to the Git repository.

trust:
  user_input:
    - "branch name (already validated by prior ref-validation step)"
    - "ref (start point) from request body"
  validation_points:
    - "Developer+ access required"
    - "Name not already taken"
    - "Start commit must be reachable"

key_transformations:
  - type: CREATE
    description: >
      New Git branch ref created at the specified start commit.

pre_invariants:
- INV-GL-USER-AUTHENTICATED
- INV-GL-BRANCH-NAME-VALID
- INV-GL-MR-CREATE-PERMISSION
post_invariants:
- INV-GL-BRANCH-EXISTS
related_interactions:
  - I-GL-REPO-REF-VALIDATE-001

error_responses:
- code: 400
  condition: Branch already exists
  response_body: "Branch already exists"
- code: 403
  condition: Requester lacks Developer access
  response_body: "Access denied"

status: ACTIVE
---
