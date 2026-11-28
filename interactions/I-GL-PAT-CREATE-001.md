---
id: I-GL-PAT-CREATE-001
name: Create Personal Access Token
from_concept: C-GL-USER
to_concept: C-GL-PAT
action: CREATE
description: >
  An authenticated user creates a personal access token with a specified name,
  set of API scopes, and optional expiry date. The token value is generated
  by a CSPRNG, displayed once in plaintext, and stored only as a SHA256 hash.
entry_points:
- EP-GL-PAT-API-CREATE
- EP-GL-PAT-WEB-CREATE

data_flow:
- mode: READ
  concept: C-GL-USER
  attribute: user_id
  notes: Token is bound to the authenticated user.
- mode: CREATE
  concept: C-GL-PAT
  attribute: token_record
  notes: Token record created with scopes, expiry, and hashed token value.

trust:
  user_input:
    - "name from request body"
    - "scopes from request body (must be validated against allowed scope list)"
    - "expires_at from request body (optional; must be a future date)"
  validation_points:
    - "Scopes must be a subset of allowed scopes for the user's access level"
    - "Expiry must be in the future if provided"
    - "Token value generated server-side via CSPRNG; plaintext returned once"

key_transformations:
  - type: CREATE
    description: >
      PAT record created with hashed token value; plaintext token value returned
      to user in response and never stored or retrievable again.

pre_invariants:
- INV-GL-USER-AUTHENTICATED
post_invariants:
- INV-GL-PAT-SCOPE-BOUNDED

error_responses:
- code: 400
  condition: Invalid or out-of-range scopes requested
  response_body: "Scopes are invalid"
- code: 400
  condition: Expiry date is in the past
  response_body: "Expires at must be a future date"
- code: 401
  condition: Request is not authenticated
  response_body: "Authentication required"

security_insights:
  red_flags:
    - "Token plaintext must only appear once in the creation response and never again"
    - "Scopes accepted by API may exceed what web UI exposes; server-side validation is mandatory"
  assumptions:
    - "Admins can create PATs on behalf of users via admin API with appropriate scope restrictions"

status: ACTIVE
---
