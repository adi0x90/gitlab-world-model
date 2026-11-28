---
id: F-GL-PROFILE-UPDATE
name: User Profile Update and Render
actor: C-GL-USER
goal: >
  Allow an authenticated user to update their profile fields and have the
  updated profile rendered safely, with input validation at storage and
  context-aware encoding at display.
trigger:
  type: user_action
  description: User submits updated profile fields via web settings form or API.
preconditions:
  - type: invariant
    invariant: INV-GL-USER-AUTHENTICATED
    description: Actor has a valid authenticated session.
  - type: invariant
    invariant: INV-GL-USER-SELF-MODIFY
    description: Actor is modifying their own profile.
steps:
  - order: 1
    actor: C-GL-USER
    interaction: I-GL-USER-UPDATE-PROFILE-001
    purpose: >
      Validate and sanitize user-supplied profile fields (username, name, bio,
      location) and persist them to the user store.
    pre:
      - INV-GL-USER-AUTHENTICATED
      - INV-GL-USER-SELF-MODIFY
      - INV-GL-INPUT-LENGTH-VALID
    post:
      - INV-GL-USER-DATA-SANITIZED
      - INV-GL-USER-UNIQUE-USERNAME
  - order: 2
    actor: C-GL-HTML-RENDERER
    interaction: I-GL-PROFILE-RENDER-001
    purpose: >
      Render the updated profile fields into HTML using context-aware encoding
      so the stored data is safe for display across all output contexts.
    pre:
      - INV-GL-PROFILE-EXISTS
      - INV-GL-RENDER-CONTEXT-KNOWN
    post:
      - INV-GL-USER-DATA-HTML-ENCODED
      - INV-GL-OUTPUT-CONTEXT-AWARE
      - INV-GL-RENDER-NO-SCRIPT
postconditions:
  - type: invariant
    invariant: INV-GL-USER-DATA-HTML-ENCODED
    description: All stored profile fields are encoded for their display context.
  - type: invariant
    invariant: INV-GL-RENDER-NO-SCRIPT
    description: No unencoded script-capable characters appear in rendered output.
status: ACTIVE
---

## Security Notes

The two-step sequence here captures the stored XSS attack surface: step 1 is
the injection boundary (where attacker-controlled data enters the store) and
step 2 is the rendering boundary (where stored data becomes HTML). Defense-in-depth
requires both: input sanitization in step 1 reduces what can be stored, and
output encoding in step 2 ensures that whatever was stored cannot execute in the
browser even if input validation was incomplete.
