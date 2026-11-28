---
id: F-GL-2FA-ENROLL
name: Two-Factor Authentication TOTP Enrollment
actor: C-GL-USER
goal: >
  Allow an authenticated user to enroll a TOTP authenticator app and activate
  two-factor authentication on their account, requiring a valid TOTP code at
  every subsequent sign-in.
trigger:
  type: user_action
  description: Authenticated user navigates to 2FA enrollment in account security settings.
preconditions:
  - type: invariant
    invariant: INV-GL-USER-AUTHENTICATED
    description: Actor holds a valid authenticated session.
steps:
  - order: 1
    actor: C-GL-USER
    interaction: I-GL-2FA-ENROLL-001
    purpose: >
      Generate a TOTP secret server-side and return a QR code and manual entry
      key for the user to scan with their authenticator app.
    pre:
      - INV-GL-USER-AUTHENTICATED
    post:
      - INV-GL-2FA-SECRET-PENDING
  - order: 2
    actor: C-GL-USER
    interaction: I-GL-2FA-CONFIRM-001
    purpose: >
      Accept the first TOTP code from the authenticator app to confirm correct
      setup; activate 2FA on the account and generate single-use backup codes.
    pre:
      - INV-GL-USER-AUTHENTICATED
      - INV-GL-2FA-SECRET-PENDING
    post:
      - INV-GL-USER-2FA-ENABLED
postconditions:
  - type: invariant
    invariant: INV-GL-USER-2FA-ENABLED
    description: Two-factor authentication is active; backup codes are generated and shown once.
status: ACTIVE
---
