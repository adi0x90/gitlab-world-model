---
id: C-GL-HTML-RENDERER
name: HTML Output Encoding/Sanitization
status: ACTIVE
version: 1.0.0
archetype: Processor/Sanitizer
promise: An HTML Renderer safely transforms user-provided content into HTML for display,
  applying context-aware encoding and sanitization to prevent cross-site scripting
  (XSS) while preserving legitimate formatting.
attributes:
- name: rendererId
  type: string
  description: Unique identifier for renderer instance
  sensitive: false
- name: inputContext
  type: enum
  description: Source type of content
  sensitive: false
- name: outputContext
  type: enum
  description: Where HTML will be inserted
  sensitive: false
- name: allowedTags
  type: array
  description: HTML tags permitted in output
  sensitive: false
- name: allowedAttributes
  type: array
  description: HTML attributes permitted (href, src, class, etc.)
  sensitive: false
- name: sanitizerEngine
  type: string
  description: Sanitization library (DOMPurify, sanitize-html, etc.)
  sensitive: false
- name: encodingMode
  type: enum
  description: Encoding strategy
  sensitive: false
entry_points:
- EP-GL-RENDER-API-RENDER
- EP-GL-RENDER-WEB-DISPLAY
---

## Atomicity
Atomic (single-purpose processor)

## States
N/A (stateless processor)

## Security Investigation Candidates
- XSS via insufficient context-aware encoding (attribute vs. body vs. script)
- Mutation XSS (mXSS) via browser parsing quirks after sanitization
- Bypassing sanitizer via Unicode normalization or encoding tricks
- DOM clobbering via allowed id/name attributes
- CSS injection via style attributes or <style> tags
- SVG-based XSS via allowed SVG elements
- Template injection in client-side rendering frameworks
- Dangling markup injection stealing page content
- Content-Type sniffing causing HTML interpretation
- XSS via PDF/image metadata rendered as HTML
- Double-encoding attacks bypassing filters
- Protocol-relative URL injection (//evil.com)

## Notes
HTML Renderer is the critical output encoding layer that prevents XSS. CVE-2023-5933 was an XSS vulnerability where usernames containing HTML were not properly sanitized before being rendered in the UI. The username field was expected to be plain text but the renderer did not apply HTML escaping when outputting to HTML body context. This concept is distinct from C-GL-BLOB-VIEWER (which renders file contents) and C-GL-PARSER (which parses structured data) - HTML Renderer specifically handles the final HTML encoding step before content reaches the browser. The key insight is context-aware encoding: the same string requires different escaping when placed in HTML body vs. HTML attribute vs. JavaScript string vs. URL parameter. Most XSS vulnerabilities occur at context boundaries where the wrong encoding is applied.
