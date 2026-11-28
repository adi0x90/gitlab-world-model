---
id: F-GL-PROFILE-RENDER
name: User Profile Render with Context-Aware Encoding
actor: C-GL-HTML-RENDERER
goal: >
  Render a user profile page from stored profile fields using context-aware
  encoding at every output boundary to prevent stored XSS.
trigger:
  type: user_action
  description: Viewer requests a user profile page (web or API rendering).
preconditions:
  - type: invariant
    invariant: INV-GL-PROFILE-EXISTS
    description: User profile record exists and is accessible.
  - type: invariant
    invariant: INV-GL-RENDER-CONTEXT-KNOWN
    description: Output rendering context (body, attribute, JS string, URL) is established.
steps:
  - order: 1
    actor: C-GL-HTML-RENDERER
    interaction: I-GL-PROFILE-RENDER-001
    purpose: >
      Read profile fields (username, name, bio, avatar_url) and apply
      context-aware encoding to produce a safe HTML page.
    pre:
      - INV-GL-PROFILE-EXISTS
      - INV-GL-RENDER-CONTEXT-KNOWN
    post:
      - INV-GL-USER-DATA-HTML-ENCODED
      - INV-GL-OUTPUT-CONTEXT-AWARE
  - order: 2
    actor: C-GL-HTML-RENDERER
    interaction: I-GL-USERNAME-DISPLAY-001
    purpose: >
      Apply the correct encoding function to the username field for its
      specific output context (body, attribute, JS string, or URL).
    pre:
      - INV-GL-USER-EXISTS
      - INV-GL-RENDER-CONTEXT-KNOWN
    post:
      - INV-GL-RENDER-NO-SCRIPT
      - INV-GL-RENDER-CONTEXT-ESCAPE
postconditions:
  - type: invariant
    invariant: INV-GL-RENDER-NO-SCRIPT
    description: No unencoded script-capable characters appear in rendered output.
  - type: invariant
    invariant: INV-GL-OUTPUT-CONTEXT-AWARE
    description: Each field is encoded for its specific output context.
status: ACTIVE
---

## Security Notes

The ordering of steps matters: profile fields must be loaded and encoded
(step 1) before the username is placed into its specific output contexts
(step 2). The risk is that step 2 uses a different encoding than the
template engine's auto-escape — non-body contexts (HTML attributes,
JavaScript strings, URLs, event handlers) require explicit encoding that
the template engine does not provide automatically.
