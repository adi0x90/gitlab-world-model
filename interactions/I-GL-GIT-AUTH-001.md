---
id: I-GL-GIT-AUTH-001
name: Authenticate Git Client and Authorize Repository Access
from_concept: C-GL-USER
to_concept: C-GL-REPOSITORY
action: READ
description: >
  The Git smart-HTTP or SSH layer authenticates the client (via PAT, password,
  or SSH key) and verifies that the authenticated user holds at least the
  required access level for the requested operation (pull = Guest+,
  push = Developer+) on the target repository.
entry_points:
- EP-GL-REPO-API-CLONE
- EP-GL-REPO-API-PUSH

data_flow:
- mode: READ
  concept: C-GL-USER
  attribute: password_hash
  notes: For HTTP basic auth; PAT or deploy token also accepted.
- mode: READ
  concept: C-GL-SSH-KEY
  attribute: fingerprint
  notes: For SSH auth; incoming key fingerprint matched against stored keys.
- mode: READ
  concept: C-GL-MEMBERSHIP
  attribute: access_level
  notes: Access level must satisfy the operation (clone vs. push).

trust:
  user_input:
    - "HTTP Authorization header (basic auth credentials or Bearer PAT)"
    - "SSH public key presented by client"
  validation_points:
    - "Credentials validated before any repository data is returned"
    - "Operation type (clone/push) mapped to minimum required access level"

key_transformations:
  - type: STATE_CHANGE
    description: >
      Git client identity established and access level confirmed; subsequent
      pack negotiation proceeds only if authorization passes.

pre_invariants:
- INV-GL-REPO-READ-AUTHZ
post_invariants:
- INV-GL-GIT-CLIENT-AUTHORIZED
related_interactions:
  - I-GL-GIT-PUSH-001

error_responses:
- code: 401
  condition: Credentials are missing or invalid
  response_body: "HTTP Basic: Access denied"
- code: 403
  condition: Authenticated user lacks required access level for the operation
  response_body: "You are not allowed to push code to this project"

security_insights:
  red_flags:
    - "PAT scopes must be checked: read_repository for clone, write_repository for push"
    - "Deploy keys provide repo-scoped access; their scope must be enforced here"
  assumptions:
    - "HTTP Basic with username=anything and password=PAT is the recommended auth pattern for Git clients"

status: ACTIVE
---
