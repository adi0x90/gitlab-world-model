---
id: I-GL-2FA-ENROLL-001
name: Enroll TOTP Two-Factor Authentication
from_concept: C-GL-USER
to_concept: C-GL-USER
action: UPDATE
description: >
  An authenticated user initiates TOTP enrollment. The service generates a
  TOTP secret, encodes it as a QR code URI, and presents it to the user.
  The secret is not committed to the account until the user confirms a valid
  TOTP code (I-GL-2FA-CONFIRM-001).
entry_points:
- EP-GL-2FA-WEB-ENROLL

data_flow:
- mode: READ
  concept: C-GL-USER
  attribute: otp_required_for_login
  notes: Must be false — cannot re-enroll without first disabling existing 2FA.
- mode: WRITE
  concept: C-GL-USER
  attribute: otp_secret_key
  notes: Pending TOTP secret generated (not yet active until confirmed).

trust:
  user_input: []
  validation_points:
    - "TOTP secret generated server-side via CSPRNG; minimum 160 bits"
    - "QR code contains otpauth:// URI with issuer and account label"

key_transformations:
  - type: UPDATE
    description: >
      Pending TOTP secret stored; QR code and manual entry key returned to user
      for configuration in authenticator app.

pre_invariants:
- INV-GL-USER-AUTHENTICATED
post_invariants:
- INV-GL-2FA-SECRET-PENDING

error_responses:
- code: 403
  condition: 2FA is already enabled on the account
  response_body: "Two-factor authentication is already enabled"
- code: 401
  condition: Session is not authenticated
  response_body: "Authentication required"

security_insights:
  red_flags:
    - "TOTP secret must not be logged or included in responses beyond the initial QR code display"
    - "Secret must be encrypted at rest or stored in a secrets store"
  assumptions:
    - "Backup codes are generated at enrollment completion, not at this step"

status: ACTIVE
---
