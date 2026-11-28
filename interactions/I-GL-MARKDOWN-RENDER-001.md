---
id: I-GL-MARKDOWN-RENDER-001
name: Render Markdown to Sanitized HTML
from_concept: C-GL-USER
to_concept: C-GL-PARSER
action: READ
description: >
  Converts user-supplied Markdown content (issue descriptions, MR descriptions,
  comments) into HTML. The renderer must sanitize the output to strip disallowed
  HTML tags and attributes. GitLab Flavored Markdown (GFM) extensions (mentions,
  references, task lists) are resolved server-side during rendering.
entry_points:
- EP-GL-PARSER-MARKDOWN-RENDER
- EP-GL-RENDER-API-RENDER

data_flow:
- mode: READ
  concept: C-GL-PARSER
  attribute: markdown_source
  notes: Raw Markdown string to be rendered (attacker-controlled content).
- mode: CREATE
  concept: C-GL-HTML-RENDERER
  attribute: sanitized_html
  notes: HTML output after rendering and sanitization pass.

trust:
  user_input:
    - "markdown content from issue/MR description or comment body (attacker-controlled)"
  validation_points:
    - "HTML sanitizer must run after Markdown rendering to strip script tags and event handlers"
    - "Allowed HTML tags and attributes are allowlisted, not denylisted"
    - "GitLab references (mentions, issue links) resolved server-side before output"

key_transformations:
  - type: CREATE
    description: >
      Markdown source converted to sanitized HTML; GFM extensions resolved;
      output is safe for inline embedding in web pages.

pre_invariants:
- INV-GL-PARSER-RESOURCE-BOUND
post_invariants:
- INV-GL-HTML-OUTPUT-CONTEXT-ENCODING-ENFORCED
- INV-GL-RENDER-NO-SCRIPT

error_responses:
- code: 400
  condition: Input exceeds maximum allowed Markdown size
  response_body: "Content is too long"
- code: 503
  condition: Markdown rendering service is unavailable
  response_body: "Service unavailable"

security_insights:
  red_flags:
    - "Markdown parsers that allow raw HTML pass-through require an additional HTML sanitization step"
    - "GFM reference resolution can trigger server-side requests; ensure references are restricted to internal objects"

status: ACTIVE
---
