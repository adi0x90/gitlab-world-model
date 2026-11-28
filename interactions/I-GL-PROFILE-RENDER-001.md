---
id: I-GL-PROFILE-RENDER-001
name: User Profile Rendered to HTML
from_concept: C-GL-USER-PROFILE
to_concept: C-GL-HTML-RENDERER
action: EXECUTE
description: >
  The user profile is rendered to HTML for display in web pages. User-provided
  content (username, name, bio) must be properly encoded for the HTML output
  context to prevent cross-site scripting attacks.
entry_points:
- EP-GL-PROFILE-WEB-READ
- EP-GL-PROFILE-API-READ
- EP-GL-REPO-API-COMMIT-READ
- EP-GL-PROJECT-WEB-READ
- EP-GL-MR-API-READ
data_flow:
- mode: READ
  concept: C-GL-USER-PROFILE
  attribute: username
  notes: Username field. Attacker-controlled stored input — primary stored XSS vector.
- mode: READ
  concept: C-GL-USER-PROFILE
  attribute: name
  notes: Display name. Attacker-controlled stored input.
- mode: READ
  concept: C-GL-USER-PROFILE
  attribute: bio
  notes: Bio text. Attacker-controlled stored input.
- mode: READ
  concept: C-GL-USER-PROFILE
  attribute: avatar_url
  notes: Avatar URL. Attacker-controlled stored input.
- mode: READ
  concept: C-GL-HTML-RENDERER
  attribute: render_context
  notes: Output context (html_body, html_attribute, javascript, url). Determines encoding strategy.
- mode: CREATE
  concept: C-GL-HTML-RENDERER
  attribute: html_page
  notes: Rendered HTML page with context-aware encoded user data.
trust:
  user_input:
    - "username from stored user profile (attacker-controlled)"
    - "name from stored user profile (attacker-controlled)"
    - "bio from stored user profile (attacker-controlled)"
    - "avatar_url from stored user profile (attacker-controlled)"
  output_encoding:
    - "HTML entity encoding for body context (<, >, &, \", ')"
    - "JavaScript encoding for JS string context"
    - "Attribute encoding for HTML attribute context"
    - "URL encoding for URL parameter context"
key_transformations:
  - type: CREATE
    description: >
      User profile fields (username, name, bio, avatar_url) context-encoded
      for the HTML output; encoding strategy is selected per output context
      (body, attribute, JS string, URL) before the page is emitted.
pre_invariants:
- INV-GL-PROFILE-EXISTS
- INV-GL-RENDER-CONTEXT-KNOWN
post_invariants:
- INV-GL-USER-DATA-HTML-ENCODED
- INV-GL-OUTPUT-CONTEXT-AWARE
- INV-GL-RENDER-NO-SCRIPT
error_responses:
- code: 404
  condition: User profile not found
  response_body: "User not found"
  related_invariant: INV-GL-PROFILE-EXISTS
- code: 500
  condition: Template rendering fails
  response_body: "Internal error"
security_insights:
  red_flags:
    - "Username field inserted into HTML without encoding is the primary stored XSS vector"
    - "Context-aware encoding required: auto-escaping covers HTML body but NOT JS/attribute/URL contexts"
    - "Username appears in many surfaces: profile pages, commit logs, issue comments, MR assignees, search results, notifications"
  assumptions:
    - "Template engine provides auto-escaping for HTML body context"
    - "Developers must explicitly handle non-body contexts (JS strings, attributes, URLs)"
related_interactions:
  - I-GL-USERNAME-DISPLAY-001
status: ACTIVE
---

## Security Notes

The username field was inserted into HTML templates without proper encoding,
enabling stored XSS. The critical insight is context-aware encoding: a username
in an HTML body needs HTML entity encoding (`<` → `&lt;`), but the same
username in a JavaScript string needs JavaScript encoding, and in an HTML
attribute needs attribute encoding. Most template engines provide auto-escaping
for HTML body context, but developers must explicitly handle other contexts.

Check all places where username appears: profile pages, commit logs, issue
comments, MR assignees, search results, notifications.
