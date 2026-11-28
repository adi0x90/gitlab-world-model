---
id: I-GL-USER-UPDATE-PROFILE-001
name: User Updates Profile Information
from_concept: C-GL-USER
to_concept: C-GL-USER-PROFILE
action: UPDATE
description: >
  An authenticated user updates their profile information including username,
  display name, bio, and other fields. User-provided content may be rendered in
  HTML contexts and must be sanitized appropriately.
entry_points:
- EP-GL-USER-API-UPDATE
- EP-GL-PROFILE-API-UPDATE
- EP-GL-PROFILE-WEB-UPDATE
- EP-GL-USER-WEB-CREATE
data_flow:
- mode: READ
  concept: C-GL-USER
  attribute: user_id
  notes: Authenticated user initiating the update.
- mode: WRITE
  concept: C-GL-USER-PROFILE
  attribute: username
  notes: Attacker-controlled. Max 255 chars. May contain HTML-significant characters.
- mode: WRITE
  concept: C-GL-USER-PROFILE
  attribute: name
  notes: Display name. Attacker-controlled, rendered in HTML contexts.
- mode: WRITE
  concept: C-GL-USER-PROFILE
  attribute: bio
  notes: Free-text bio. Attacker-controlled, rendered in HTML contexts.
- mode: WRITE
  concept: C-GL-USER-PROFILE
  attribute: location
  notes: Location field. Attacker-controlled.
trust:
  user_input:
    - "username from user input (high sensitivity)"
    - "name from user input"
    - "bio from user input"
    - "location from user input"
  validation_points:
    - "Field length validation"
    - "Content sanitization before storage"
    - "Username uniqueness check"
  output_encoding:
    - "All profile fields must be HTML-encoded when rendered in web contexts"
key_transformations:
  - type: UPDATE
    description: >
      User-supplied profile fields (username, name, bio, location) sanitized and
      stored; downstream rendering interactions are responsible for context-aware
      output encoding before any field appears in HTML.
pre_invariants:
- INV-GL-USER-AUTHENTICATED
- INV-GL-USER-SELF-MODIFY
- INV-GL-INPUT-LENGTH-VALID
post_invariants:
- INV-GL-USER-DATA-SANITIZED
- INV-GL-USER-UNIQUE-USERNAME
- INV-GL-PROFILE-CONSISTENT
error_responses:
- code: 400
  condition: Input validation fails (length, format)
  response_body: "Invalid profile data"
  related_invariant: INV-GL-INPUT-LENGTH-VALID
- code: 403
  condition: User cannot modify target profile
  response_body: "Access denied"
  related_invariant: INV-GL-USER-SELF-MODIFY
- code: 409
  condition: Username already taken
  response_body: "Username is already in use"
  related_invariant: INV-GL-USER-UNIQUE-USERNAME
- code: 422
  condition: Input contains disallowed content
  response_body: "Profile contains invalid characters"
  related_invariant: INV-GL-USER-DATA-SANITIZED
security_insights:
  red_flags:
    - "Username field stored without sanitization enables stored XSS"
    - "Profile fields rendered in HTML across multiple contexts (admin views, feeds, comments)"
  assumptions:
    - "Output encoding is applied consistently in all rendering contexts"
    - "Input sanitization provides defense-in-depth, not sole defense"
status: ACTIVE
---

## Security Notes

Profile fields stored here are rendered in HTML across multiple downstream surfaces
(profile pages, admin views, comment threads, feeds). The storage interaction is the
injection boundary: fields not sanitized on input may carry payloads that later
reach rendering contexts where output encoding is inconsistent or absent.

Defense strategy: (1) restrict username to an allowlist (alphanumeric + limited
special chars) to eliminate most payloads at input; (2) strip or escape HTML tags
from free-text fields (bio, name, location) on write; (3) treat output encoding in
rendering interactions as the final — not sole — defense layer. Note that legitimate
usernames may contain characters like `<`, `>`, `&` that require encoding when
rendered.
