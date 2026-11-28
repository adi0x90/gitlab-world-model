---
id: F-GL-FILE-VIEW
name: Repository File View with Syntax Highlighting
actor: C-GL-BLOB-VIEWER
goal: >
  Render a repository file to a viewer with syntax highlighting, enforcing
  resource bounds during parsing and sanitizing all file content before it
  appears in HTML output.
trigger:
  type: user_action
  description: User requests a blob view for a repository file via web UI or API.
preconditions:
  - type: invariant
    invariant: INV-GL-PARSER-SIZE-LIMIT
    description: File size is within the parser pre-check limit.
  - type: invariant
    invariant: INV-GL-PARSER-TIMEOUT-SET
    description: Per-operation timeout is configured before parsing begins.
steps:
  - order: 1
    actor: C-GL-BLOB-VIEWER
    interaction: I-GL-FILE-PARSE-001
    purpose: >
      Parse raw file content into a structured AST within enforced size, timeout,
      and backtracking limits; fail fast if resource bounds are exceeded.
    pre:
      - INV-GL-PARSER-SIZE-LIMIT
      - INV-GL-PARSER-TIMEOUT-SET
      - INV-GL-PARSER-TYPE-SUPPORTED
    post:
      - INV-GL-PARSER-TIMEOUT
      - INV-GL-PARSER-RESOURCE-BOUND
  - order: 2
    actor: C-GL-BLOB-VIEWER
    interaction: I-GL-HIGHLIGHTED-HTML-RENDER-001
    purpose: >
      Render the parsed AST into syntax-highlighted HTML with all file-content
      tokens HTML-escaped and script-capable constructs sanitized.
    pre:
      - INV-GL-PARSER-RESOURCE-BOUND
      - INV-GL-VIEWER-SANITIZE
    post:
      - INV-GL-RENDER-NO-SCRIPT
      - INV-GL-USER-DATA-HTML-ENCODED
postconditions:
  - type: invariant
    invariant: INV-GL-RENDER-NO-SCRIPT
    description: No unencoded file content that could execute as script in the browser.
  - type: invariant
    invariant: INV-GL-PARSER-RESOURCE-BOUND
    description: Parsing completed within enforced CPU, memory, and time limits.
status: ACTIVE
---

## Related Artifacts

- **Scenario**: S-GL-REDOS-CARGO-001 (ReDoS attack surface in step 1 for manifest files)
- **Flow**: F-GL-CARGO-PARSE (focused 3-step flow for manifest-specific parsing chain)
