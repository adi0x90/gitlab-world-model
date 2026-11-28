---
id: I-GL-EMAIL-VERIFY-SEND-001
name: Send Email Verification Message
from_concept: C-GL-USER
to_concept: C-GL-NOTIFICATION
action: CREATE
description: >
  After account registration, a confirmation email with a time-limited token
  is sent to the user's email address. Clicking the link in the email confirms
  ownership of the address and activates the account. Tokens must be single-use
  and expire after a bounded period.
entry_points:
- EP-GL-USER-WEB-CREATE
- EP-GL-NOTIFY-DISPATCH

data_flow:
- mode: READ
  concept: C-GL-USER
  attribute: email
  notes: Destination address for the confirmation email.
- mode: CREATE
  concept: C-GL-NOTIFICATION
  attribute: email_message
  notes: Confirmation email with a single-use, time-limited verification link.

trust:
  user_input:
    - "email address from user registration (must be validated before sending)"
  validation_points:
    - "Token is cryptographically random, minimum 128 bits"
    - "Token expires after configured period (default: 2 days)"
    - "Token is single-use; marked consumed after first use"

key_transformations:
  - type: CREATE
    description: >
      Email confirmation token created and stored; confirmation email dispatched
      to the user-supplied address.

pre_invariants:
- INV-GL-USER-EMAIL-UNCONFIRMED
post_invariants:
- INV-GL-EMAIL-VERIFICATION-SENT

error_responses:
- code: 500
  condition: SMTP/mailer service unavailable
  response_body: "Unable to send confirmation email"
- code: 429
  condition: Too many resend requests
  response_body: "Too many attempts, please wait"

security_insights:
  red_flags:
    - "Email enumeration: sending confirmation email to attacker-supplied address may reveal whether it is registered"
  assumptions:
    - "Verification tokens are stored as hashed values"

status: ACTIVE
---
