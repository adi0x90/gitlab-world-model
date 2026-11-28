---
id: I-GL-2FA-CONFIRM-001
name: Confirm TOTP Enrollment with First Code
from_concept: C-GL-USER
to_concept: C-GL-USER
action: UPDATE
description: >
  The user submits the first TOTP code from their authenticator app. If valid,
  the pending TOTP secret is activated on the account, 2FA is enabled, and
  backup recovery codes are generated and returned once. After this, all logins
  require TOTP in addition to the password.
entry_points:
- EP-GL-2FA-WEB-ENROLL

data_flow:
- mode: READ
  concept: C-GL-USER
  attribute: otp_secret_key
  notes: Pending secret used to verify the submitted TOTP code.
- mode: WRITE
  concept: C-GL-USER
  attribute: otp_required_for_login
  notes: Set to true once enrollment is confirmed.
- mode: CREATE
  concept: C-GL-USER
  attribute: otp_backup_codes
  notes: Backup codes generated and returned plaintext once; stored as hashed values.

trust:
  user_input:
    - "otp_attempt (6-digit TOTP code) from form submission"
  validation_points:
    - "TOTP code validated with ±1 time-step tolerance to account for clock skew"
    - "Code must not be reusable within the same time step"

key_transformations:
  - type: UPDATE
    description: >
      2FA activated: otp_required_for_login set to true; backup recovery codes
      created and displayed to user once in plaintext (stored as hashes).

pre_invariants:
- INV-GL-USER-AUTHENTICATED
- INV-GL-2FA-SECRET-PENDING
post_invariants:
- INV-GL-USER-2FA-ENABLED

error_responses:
- code: 422
  condition: TOTP code is invalid or expired
  response_body: "Invalid two-factor code"

security_insights:
  red_flags:
    - "Backup codes must be shown only once and stored as hashes"
    - "Allowing code reuse within the same window permits replay attacks"
  assumptions:
    - "System clock drift between server and authenticator app handled by ±1 step tolerance"

status: ACTIVE
---
