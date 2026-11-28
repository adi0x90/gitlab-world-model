---
id: I-GL-PASSWORD-RESET-REQUEST-001
name: Request Password Reset Token
from_concept: C-GL-USER
to_concept: C-GL-NOTIFICATION
action: CREATE
description: >
  An unauthenticated visitor submits their email address to request a password
  reset. The service generates a time-limited, single-use reset token and sends
  it to the address if it matches a registered account. The response must be
  identical whether or not the email is registered to prevent enumeration.
entry_points:
- EP-GL-USER-API-PASSWORD-RESET

data_flow:
- mode: READ
  concept: C-GL-USER
  attribute: email
  notes: Looked up to find matching account; result is not disclosed in response.
- mode: CREATE
  concept: C-GL-NOTIFICATION
  attribute: email_message
  notes: Reset email sent only if account exists; response is identical either way.

trust:
  user_input:
    - "email from request body (attacker-controlled; enumeration risk)"
  validation_points:
    - "Response body and status code identical whether email is registered or not"
    - "Token is CSPRNG-generated, minimum 128 bits of entropy"
    - "Token expires after configured period (default: 6 hours)"
    - "Rate limiting enforced per IP and per email"

key_transformations:
  - type: CREATE
    description: >
      Password reset token created and stored; email dispatched if account exists;
      response reveals no information about account existence.

pre_invariants:
- INV-GL-SESSION-NOT-ACTIVE
post_invariants:
- INV-GL-PASSWORD-RESET-TOKEN-ISSUED

error_responses:
- code: 429
  condition: Rate limit exceeded for password reset requests
  response_body: "Too many requests"

security_insights:
  red_flags:
    - "Any timing or response difference between registered and unregistered email allows enumeration"
    - "Reset token must be invalidated after use or expiry; previous tokens invalidated on new request"
  assumptions:
    - "Reset link uses HTTPS with token in path/query, not fragment"

status: ACTIVE
---
