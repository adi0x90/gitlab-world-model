---
id: EP-GL-VIEWER-WEB-RENDER
title: Blob Viewer (Web Render)
owner_concept: C-GL-BLOB-VIEWER
method: GET
path: /{namespace}/{project}/-/blob/{ref}/{file_path}
action: READ
auth_required: false
status: DRAFT
tangible_locations:
- kind: web_url
  web_url_template: https://{host}/{namespace}/{project}/-/blob/{ref}/{file_path}
  example_urls:
  - https://gitlab.com/gitlab-org/gitlab/-/blob/master/Cargo.toml
  - https://gitlab.example.com/company/project/-/blob/main/README.md
attacker_controlled_inputs:
- file_path (chooses which blob to render)
- file content bytes (untrusted repository content)
exposes:
- ref: C-GL-FILE.content
  exposure_mode: DISCLOSE
  notes: Rendered file representation (HTML/text)
governed_by_invariants:
- INV-GL-BLOB-SIZE-LIMITED
- INV-GL-PARSE-TIME-BOUNDED
- INV-GL-REGEX-NO-CATASTROPHIC-BACKTRACK
description: View rendered file in web UI with syntax highlighting
---

## Security Side Effects

- CPU time / memory consumption during parsing/rendering (DoS surface)
- Parser/renderer error messages (bounded; must not leak secrets)

## Vulnerability Mapping

- **CVE-2023-6159**: ReDoS via catastrophic backtracking in Cargo.toml parsing triggered from this surface.
