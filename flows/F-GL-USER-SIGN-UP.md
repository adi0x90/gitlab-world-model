---
id: F-GL-USER-SIGN-UP
name: User Registration with Email Verification
actor: C-GL-USER
goal: >
  Allow a new visitor to create a GitLab account by registering with unique
  credentials and confirming ownership of the email address before full access
  is granted.
trigger:
  type: user_action
  description: Visitor submits registration form at /users/sign_up.
preconditions:
  - type: invariant
    invariant: INV-GL-SESSION-NOT-ACTIVE
    description: Registrant does not already hold an authenticated session.
steps:
  - order: 1
    actor: C-GL-USER
    interaction: I-GL-USER-REGISTER-001
    purpose: >
      Validate username uniqueness and format, email uniqueness, and password
      strength; create an inactive user record pending email confirmation.
    pre:
      - INV-GL-SESSION-NOT-ACTIVE
    post:
      - INV-GL-USER-EMAIL-UNCONFIRMED
  - order: 2
    actor: C-GL-USER
    interaction: I-GL-EMAIL-VERIFY-SEND-001
    purpose: >
      Generate a time-limited, single-use verification token and dispatch a
      confirmation email to the submitted address.
    pre:
      - INV-GL-USER-EMAIL-UNCONFIRMED
    post:
      - INV-GL-EMAIL-VERIFICATION-SENT
postconditions:
  - type: invariant
    invariant: INV-GL-EMAIL-VERIFICATION-SENT
    description: Confirmation email dispatched; account remains inactive until the link is clicked.
status: ACTIVE
---
