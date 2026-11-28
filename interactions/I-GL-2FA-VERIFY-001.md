---
id: I-GL-2FA-VERIFY-001
name: Verify TOTP Code at Sign-In and Issue Session
from_concept: C-GL-USER
to_concept: C-GL-SESSION
action: CREATE
description: >
  After primary credential verification, if the account has 2FA enabled, the
  user must submit a valid TOTP code or backup recovery code. On success, an
  authenticated session is issued. The partial-auth state (password verified,
  2FA pending) must be maintained separately from full authentication.
entry_points:
- EP-GL-2FA-WEB-VERIFY

data_flow:
- mode: READ
  concept: C-GL-USER
  attribute: otp_secret_key
  notes: Used to verify the submitted TOTP code.
- mode: READ
  concept: C-GL-USER
  attribute: otp_backup_codes
  notes: Checked if user submits a backup code instead of TOTP.
- mode: CREATE
  concept: C-GL-SESSION
  attribute: session_token
  notes: Full authenticated session issued after successful 2FA verification.

trust:
  user_input:
    - "otp_attempt (6-digit TOTP or backup code) from form submission"
  validation_points:
    - "TOTP code validated; backup codes consumed and invalidated after use"
    - "Rate limiting enforced on TOTP submission to prevent brute-force enumeration"
    - "Session promoted from partial-auth to full-auth after verification"

key_transformations:
  - type: CREATE
    description: >
      Full authenticated session created after successful TOTP verification;
      partial-auth session state destroyed.

pre_invariants:
- INV-GL-CREDENTIAL-VERIFIED
- INV-GL-USER-2FA-ENABLED
post_invariants:
- INV-GL-USER-AUTHENTICATED
- INV-GL-SESSION-TOKEN-SECURE

error_responses:
- code: 422
  condition: TOTP code is invalid or backup code already used
  response_body: "Invalid two-factor code"
- code: 429
  condition: Too many failed TOTP attempts
  response_body: "Too many attempts"

security_insights:
  red_flags:
    - "Partial-auth session must be isolated so it cannot access protected resources before 2FA is complete"
    - "Backup codes must be single-use; consumed on first successful use"
  assumptions:
    - "TOTP codes are never logged in access logs or error messages"

status: ACTIVE
---
