---
id: I-GL-AUTHENTICATE-001
name: User Authenticates with Credentials
from_concept: C-GL-USER
to_concept: C-GL-USER
action: READ
description: >
  The user submits credentials (password, OAuth token, SAML assertion, or LDAP
  bind) and the authentication service verifies them against stored records.
  On success, a credential-validity signal is returned to the session issuance
  layer. Rate limiting and account lockout must be enforced to prevent brute force.
entry_points:
- EP-GL-USER-WEB-LOGIN

data_flow:
- mode: READ
  concept: C-GL-USER
  attribute: password_hash
  notes: Password is hashed client-side; stored hash is retrieved and compared.
- mode: READ
  concept: C-GL-USER
  attribute: account_locked
  notes: Account must not be locked before verifying credentials.
- mode: READ
  concept: C-GL-USER
  attribute: otp_required_for_login
  notes: Determines whether a second factor (TOTP) is required after this step.

trust:
  user_input:
    - "username or email from request body"
    - "password from request body (sensitive)"
    - "oauth_code from OAuth callback params"
  validation_points:
    - "Credential comparison via constant-time comparison to prevent timing attacks"
    - "Rate limiting enforced per account and per IP"
    - "Account lockout threshold enforced before revealing invalid credential reason"

key_transformations:
  - type: STATE_CHANGE
    description: >
      Credential validity is established or denied; on success, the caller
      proceeds to session issuance or MFA verification.

pre_invariants:
- INV-GL-SESSION-NOT-ACTIVE
post_invariants:
- INV-GL-CREDENTIAL-VERIFIED
related_interactions:
  - I-GL-SESSION-ISSUE-001
  - I-GL-2FA-VERIFY-001

error_responses:
- code: 401
  condition: Credentials do not match any account record
  response_body: "Invalid login or password"
- code: 401
  condition: Account is locked due to excessive failed attempts
  response_body: "Account locked"
- code: 422
  condition: Required credential fields are missing
  response_body: "Login and password required"

security_insights:
  red_flags:
    - "Timing differences in error responses can reveal valid usernames"
    - "Brute-force window must be rate-limited server-side, not only via CAPTCHA"
  assumptions:
    - "Credential verification uses constant-time comparison for hash equality"
    - "OAuth and SAML code exchanges happen server-side; tokens never exposed to client"

status: ACTIVE
---
