---
id: I-GL-HIGHLIGHTED-HTML-RENDER-001
name: Blob Viewer Renders Parsed AST to Highlighted HTML
from_concept: C-GL-BLOB-VIEWER
to_concept: C-GL-HTML-RENDERER
action: CREATE
description: >
  The blob viewer renders a parsed AST or structured object into syntax-highlighted
  HTML for display. The rendered output must be sanitized — no raw file content
  may reach the HTML output without encoding, and XSS vectors (embedded scripts,
  event handlers) must be stripped.
entry_points:
- EP-GL-VIEWER-API-RENDER
- EP-GL-VIEWER-WEB-RENDER
- EP-GL-VIEWER-WEB-PREVIEW
data_flow:
- mode: READ
  concept: C-GL-PARSER
  attribute: parsed_structure
  notes: AST or structured object produced by upstream parse step. Attacker-authored content.
- mode: READ
  concept: C-GL-FILE
  attribute: file_type
  notes: Determines highlighting theme and renderer pipeline selection.
- mode: CREATE
  concept: C-GL-HTML-RENDERER
  attribute: highlighted_html
  notes: Syntax-highlighted HTML output. All file content must be HTML-escaped before insertion.
trust:
  user_input:
    - "parsed_structure derived from attacker-authored file content"
  output_encoding:
    - "All file tokens HTML-escaped before insertion into highlighted output"
    - "Script tags, event handlers, and javascript: URIs stripped or rejected"
  validation_points:
    - "Parse must have completed within resource bounds before rendering begins"
    - "Output sanitization applied after highlighting, before emission"
key_transformations:
  - type: CREATE
    description: >
      Parsed AST rendered into syntax-highlighted HTML with all file-content
      tokens HTML-escaped; sanitization strips script-capable constructs from
      the rendered output before it is returned to the caller.
pre_invariants:
- INV-GL-PARSER-RESOURCE-BOUND
- INV-GL-VIEWER-SANITIZE
post_invariants:
- INV-GL-RENDER-NO-SCRIPT
- INV-GL-USER-DATA-HTML-ENCODED
- INV-GL-VIEWER-SANITIZE
error_responses:
- code: 500
  condition: Rendering fails due to unexpected AST structure
  response_body: "Unable to render file"
- code: 422
  condition: Sanitization rejects output as unsafe
  response_body: "File content cannot be safely rendered"
  related_invariant: INV-GL-VIEWER-SANITIZE
security_insights:
  red_flags:
    - "Raw file tokens inserted into HTML without escaping enable stored XSS via repository files"
    - "Highlighting themes that inject inline styles or event handlers expand the attack surface"
  assumptions:
    - "Parsed AST structure is the canonical representation — raw file bytes are not re-read here"
    - "Sanitization runs after the highlighting pass, not before"
related_interactions:
  - I-GL-FILE-PARSE-001
status: ACTIVE
---

## Security Notes

The render step receives file content that is one step removed from raw bytes
(it arrives as a parsed AST), but the content is still attacker-authored. Every
token in the AST that appears in the HTML output must be HTML-escaped. Syntax
highlighters that inject CSS classes or inline styles require separate review to
confirm they do not create XSS vectors through class-name injection or
`style=` attribute values.
