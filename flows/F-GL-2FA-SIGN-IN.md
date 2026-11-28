---
id: F-GL-2FA-SIGN-IN
name: Two-Factor Sign-In with TOTP Verification
actor: C-GL-USER
goal: >
  Allow a user with 2FA enabled to authenticate by providing both their
  password and a valid TOTP code, with the session issued only after both
  factors are verified.
trigger:
  type: user_action
  description: User with 2FA enabled submits sign-in credentials and then a TOTP code.
preconditions:
  - type: invariant
    invariant: INV-GL-SESSION-NOT-ACTIVE
    description: User does not hold an active session.
  - type: invariant
    invariant: INV-GL-USER-2FA-ENABLED
    description: User's account has TOTP 2FA enabled.
steps:
  - order: 1
    actor: C-GL-USER
    interaction: I-GL-AUTHENTICATE-001
    purpose: >
      Verify primary credentials (password or OAuth); place session in partial-auth
      state awaiting TOTP verification.
    pre:
      - INV-GL-SESSION-NOT-ACTIVE
    post:
      - INV-GL-CREDENTIAL-VERIFIED
  - order: 2
    actor: C-GL-USER
    interaction: I-GL-2FA-VERIFY-001
    purpose: >
      Verify the TOTP code (or backup code) and promote the session from
      partial-auth to fully authenticated.
    pre:
      - INV-GL-CREDENTIAL-VERIFIED
      - INV-GL-USER-2FA-ENABLED
    post:
      - INV-GL-USER-AUTHENTICATED
      - INV-GL-SESSION-TOKEN-SECURE
postconditions:
  - type: invariant
    invariant: INV-GL-USER-AUTHENTICATED
    description: Both factors verified; full authenticated session established.
  - type: custom
    description: Partial-auth intermediate session is destroyed after TOTP verification.
status: ACTIVE
---

## Security Notes

The partial-auth session between steps 1 and 2 must be isolated: it must not
grant access to any protected resource. The step 2 TOTP verification must be
rate-limited independently to prevent brute-force enumeration of 6-digit codes.
