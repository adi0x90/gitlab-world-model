---
id: I-GL-ADMIN-USER-BLOCK-001
name: Admin Blocks or Unblocks User Account
from_concept: C-GL-USER
to_concept: C-GL-USER
action: UPDATE
description: >
  An administrator blocks or unblocks a user account. A blocked user cannot
  sign in or use the API. Blocking terminates all active sessions immediately.
  The admin role must be verified in the service layer regardless of entry point.
entry_points:
- EP-GL-USER-API-BLOCK
- EP-GL-USER-API-UNBLOCK

data_flow:
- mode: READ
  concept: C-GL-USER
  attribute: admin_role
  notes: Requester must hold the admin role; checked server-side.
- mode: READ
  concept: C-GL-USER
  attribute: user_id
  notes: Target user to block/unblock; must exist and not be the last admin.
- mode: WRITE
  concept: C-GL-USER
  attribute: state
  notes: Account state set to blocked or active.
- mode: DELETE
  concept: C-GL-SESSION
  attribute: session_token
  notes: All active sessions for the blocked user invalidated immediately.

trust:
  user_input:
    - "target user_id from URL params (IDOR risk — must be validated)"
  validation_points:
    - "Admin role verified in service layer, not only via routing middleware"
    - "Cannot block the last admin to prevent lockout"
    - "IDOR: target user must exist and be within the admin's authority"

key_transformations:
  - type: UPDATE
    description: >
      Target user account state updated to blocked/active; all active sessions
      terminated for blocked users.

pre_invariants:
- INV-GL-USER-AUTHENTICATED
- INV-GL-ADMIN-ACCESS-REQUIRED
post_invariants:
- INV-GL-USER-BLOCKED

error_responses:
- code: 403
  condition: Requester does not hold admin role
  response_body: "Access denied"
- code: 404
  condition: Target user does not exist
  response_body: "404 User Not Found"
- code: 422
  condition: Attempt to block the last admin account
  response_body: "Cannot block the last admin"

security_insights:
  red_flags:
    - "IDOR via arbitrary user_id in URL; admin must not be able to block themselves accidentally"
    - "Session invalidation must be synchronous, not eventual"

status: ACTIVE
---
