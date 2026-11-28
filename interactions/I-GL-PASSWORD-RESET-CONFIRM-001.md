---
id: I-GL-PASSWORD-RESET-CONFIRM-001
name: Confirm Password Reset and Set New Password
from_concept: C-GL-USER
to_concept: C-GL-USER
action: UPDATE
description: >
  The user clicks the reset link and submits a new password. The service
  validates the reset token (matching, unexpired, unused), applies the new
  password hash, invalidates the token and all active sessions, then issues
  a fresh authenticated session.
entry_points:
- EP-GL-USER-API-PASSWORD-RESET-CONFIRM

data_flow:
- mode: READ
  concept: C-GL-USER
  attribute: reset_password_token
  notes: Token from URL params; must match stored (hashed) value and be unexpired.
- mode: WRITE
  concept: C-GL-USER
  attribute: password_hash
  notes: New password hash written after token validation.
- mode: DELETE
  concept: C-GL-SESSION
  attribute: session_token
  notes: All existing sessions invalidated to prevent session reuse after password change.

trust:
  user_input:
    - "reset_password_token from URL query parameter (attacker-controlled)"
    - "new password from request body"
  validation_points:
    - "Token compared via constant-time comparison against stored hash"
    - "Token expiry checked; tokens older than threshold rejected"
    - "New password meets minimum strength requirements"
    - "All prior sessions invalidated after password change"

key_transformations:
  - type: UPDATE
    description: >
      Password hash replaced with new value; reset token consumed and invalidated;
      all prior sessions terminated; fresh session issued.

pre_invariants:
- INV-GL-PASSWORD-RESET-TOKEN-ISSUED
post_invariants:
- INV-GL-USER-AUTHENTICATED
- INV-GL-SESSION-TOKEN-SECURE

error_responses:
- code: 422
  condition: Reset token is expired or already used
  response_body: "Reset password token is invalid or has expired"
- code: 422
  condition: New password does not meet strength requirements
  response_body: "Password is too short"

security_insights:
  red_flags:
    - "Parallel reset requests may allow token racing if old tokens are not invalidated on new request"
    - "Failure to invalidate all sessions after reset leaves account accessible via prior sessions"
  assumptions:
    - "Reset token is stored as a digest; plaintext only exists in the email link"

status: ACTIVE
---
