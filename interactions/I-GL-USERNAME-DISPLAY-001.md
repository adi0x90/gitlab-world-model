---
id: I-GL-USERNAME-DISPLAY-001
name: HTML Renderer Displays Username
from_concept: C-GL-HTML-RENDERER
to_concept: C-GL-USER
action: READ
description: >
  The HTML renderer retrieves and displays a username in various UI contexts.
  This is the final rendering step where user data becomes visible HTML. Proper
  encoding must be applied based on the output context.
entry_points:
- EP-GL-RENDER-WEB-DISPLAY
- EP-GL-RENDER-API-RENDER
data_flow:
- mode: READ
  concept: C-GL-USER
  attribute: username
  notes: Username string. Potentially attacker-controlled (stored XSS vector).
- mode: READ
  concept: C-GL-USER
  attribute: name
  notes: Display name. Potentially attacker-controlled.
- mode: CREATE
  concept: C-GL-HTML-RENDERER
  attribute: encoded_output
  notes: Context-encoded HTML output. Encoding function selected by output context.
trust:
  user_input:
    - "username (stored attacker-controlled input)"
    - "name (stored attacker-controlled input)"
  output_encoding:
    - "HTML body: < > & \" ' → HTML entities"
    - "HTML attribute: non-alphanumeric → &#xHH; or &entity;"
    - "JavaScript string: \\ ' \" \\n \\r → \\x or \\u escapes"
    - "URL parameter: non-URL-safe → %HH encoding"
key_transformations:
  - type: CREATE
    description: >
      Raw username and display name fields context-encoded for the HTML output;
      encoding function is selected per output context (body, attribute, JS string,
      URL) before the encoded output is emitted.
pre_invariants:
- INV-GL-USER-EXISTS
- INV-GL-RENDER-CONTEXT-KNOWN
post_invariants:
- INV-GL-RENDER-NO-SCRIPT
- INV-GL-RENDER-CONTEXT-ESCAPE
- INV-GL-RENDER-NO-MUTATION
error_responses:
- code: 500
  condition: Encoding function fails or context unknown
  response_body: "Failed to render user display"
  related_invariant: INV-GL-RENDER-CONTEXT-KNOWN
- code: 404
  condition: User ID invalid or user not found
  response_body: "User not found"
  related_invariant: INV-GL-USER-EXISTS
security_insights:
  red_flags:
    - "XSS occurs when encoding is missing or wrong for the output context"
    - "Framework auto-escape covers HTML body but NOT attributes, JS strings, or URLs"
  assumptions:
    - "Content Security Policy is deployed as defense-in-depth"
    - "Template engine auto-escapes for HTML body context"
  gaps:
    - "Manual escaping required for non-body contexts (attributes, JS, URLs, event handlers)"
status: ACTIVE
---

## Security Notes

This is the precise location where XSS prevention must occur. Most frameworks
auto-escape for HTML body context, but vulnerabilities occur when username or name
fields appear in non-body contexts:
1. Attributes: `<div title="{{username}}">`
2. JavaScript: `var name = "{{username}}";`
3. Event handlers: `<button onclick="greet('{{username}}')">`
4. URLs: `<a href="/users/{{username}}">`

Use Content Security Policy as defense-in-depth to block inline script execution even if encoding fails.
