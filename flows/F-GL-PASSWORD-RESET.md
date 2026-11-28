---
id: F-GL-PASSWORD-RESET
name: Password Reset Request and Confirmation
actor: C-GL-USER
goal: >
  Allow a user who has forgotten their password to regain access by requesting
  a time-limited reset token via email and applying a new password that
  invalidates all prior sessions.
trigger:
  type: user_action
  description: >
    User clicks "Forgot your password?" and submits email address on the
    password reset request page.
preconditions:
  - type: invariant
    invariant: INV-GL-SESSION-NOT-ACTIVE
    description: User does not hold an active session (they forgot their password).
steps:
  - order: 1
    actor: C-GL-USER
    interaction: I-GL-PASSWORD-RESET-REQUEST-001
    purpose: >
      Accept an email address and dispatch a reset email if an account exists;
      response must be identical whether or not the email is registered to prevent
      enumeration.
    pre:
      - INV-GL-SESSION-NOT-ACTIVE
    post:
      - INV-GL-PASSWORD-RESET-TOKEN-ISSUED
  - order: 2
    actor: C-GL-USER
    interaction: I-GL-PASSWORD-RESET-CONFIRM-001
    purpose: >
      Validate the reset token from the email link, apply the new password hash,
      invalidate all existing sessions, and issue a fresh authenticated session.
    pre:
      - INV-GL-PASSWORD-RESET-TOKEN-ISSUED
    post:
      - INV-GL-USER-AUTHENTICATED
      - INV-GL-SESSION-TOKEN-SECURE
postconditions:
  - type: invariant
    invariant: INV-GL-USER-AUTHENTICATED
    description: User has regained access with a fresh session.
  - type: custom
    description: All sessions prior to the password reset are invalidated.
status: ACTIVE
---
