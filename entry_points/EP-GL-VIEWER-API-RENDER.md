---
id: EP-GL-VIEWER-API-RENDER
title: Blob Viewer (API Render / Raw)
owner_concept: C-GL-BLOB-VIEWER
method: GET
path: /api/v4/projects/{project_id}/repository/files/{file_path}/raw
action: READ
auth_required: true
status: DRAFT
tangible_locations:
- kind: api_url
  web_url_template: https://{host}/api/v4/projects/{project_id}/repository/files/{file_path}/raw
  example_urls:
  - https://gitlab.com/api/v4/projects/278964/repository/files/Cargo.toml/raw?ref=master
  - https://gitlab.example.com/api/v4/projects/42/repository/files/README.md/raw
parameters:
- name: project_id
  type: path
  required: true
- name: file_path
  type: path
  required: true
- name: ref
  type: query
  required: false
attacker_controlled_inputs:
- project_id
- file_path
- file content bytes (untrusted repository content)
governed_by_invariants:
- INV-GL-BLOB-SIZE-LIMITED
- INV-GL-PARSE-TIME-BOUNDED
- INV-GL-REGEX-NO-CATASTROPHIC-BACKTRACK
description: Retrieve rendered file content
---

## Security Side Effects

- CPU time / memory consumption during parsing/rendering (DoS surface)

## Vulnerability Mapping

- **CVE-2023-6159**: ReDoS class if parsing is triggered and regex execution is unbounded.
