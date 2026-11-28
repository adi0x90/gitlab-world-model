---
id: I-GL-USER-REGISTER-001
name: Register New User Account
from_concept: C-GL-USER
to_concept: C-GL-USER
action: CREATE
description: >
  A visitor submits a registration form with username, email, and password.
  The service validates uniqueness of username and email, hashes the password,
  and creates a new inactive user record pending email confirmation.
entry_points:
- EP-GL-USER-WEB-CREATE
- EP-GL-USER-API-CREATE

data_flow:
- mode: READ
  concept: C-GL-USER
  attribute: username
  notes: Check uniqueness; usernames must not collide with existing accounts or reserved paths.
- mode: READ
  concept: C-GL-USER
  attribute: email
  notes: Check uniqueness; email must not be already registered.
- mode: CREATE
  concept: C-GL-USER
  attribute: user_record
  notes: "New user created with confirmed: false, pending email verification."

trust:
  user_input:
    - "username from request body (uniqueness + format validation required)"
    - "email from request body (format + uniqueness validation required)"
    - "password from request body (minimum strength enforced)"
    - "name from request body"
  validation_points:
    - "Username format: alphanumeric, hyphens, dots; no path-traversal characters"
    - "Password minimum length and complexity enforced"
    - "Email format validated; domain not restricted unless configured"

key_transformations:
  - type: CREATE
    description: >
      New user record created in inactive state; password stored as bcrypt hash;
      email confirmation token generated for next step.

pre_invariants:
- INV-GL-SESSION-NOT-ACTIVE
post_invariants:
- INV-GL-USER-EMAIL-UNCONFIRMED

error_responses:
- code: 400
  condition: Username or email already taken
  response_body: "Username has already been taken"
- code: 400
  condition: Password too short or too weak
  response_body: "Password is too short"
- code: 422
  condition: Required fields missing or invalid format
  response_body: "Validation failed"

security_insights:
  red_flags:
    - "Username enumeration via distinct error messages for taken username vs. taken email"
    - "Reserved namespace paths (admin, root, help) must be blocked as usernames"
  assumptions:
    - "Password is hashed with bcrypt before storage; plaintext never persisted"

status: ACTIVE
---
