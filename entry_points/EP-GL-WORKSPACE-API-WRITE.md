---
id: EP-GL-WORKSPACE-API-WRITE
title: Workspace File Write (API)
owner_concept: C-GL-WORKSPACE
method: POST
path: /api/v4/workspaces/{workspace_id}/files
action: CREATE
auth_required: true
status: DRAFT
tangible_locations:
- kind: api_url
  web_url_template: https://{host}/api/v4/workspaces/{workspace_id}/files
  example_urls:
  - https://gitlab.com/api/v4/workspaces/abc123/files
parameters:
- name: workspace_id
  type: path
  required: true
- name: file_path
  type: body
  required: true
- name: content
  type: body
  required: true
attacker_controlled_inputs:
- workspace_id
- file_path (path within workspace)
- content (bytes)
governed_by_invariants:
- INV-GL-PATH-NO-TRAVERSAL
- INV-GL-PATH-CANONICAL
- INV-GL-WORKSPACE-BOUNDARY
description: Write content to a file within workspace
---

## Security Side Effects

- Filesystem write within workspace rootPath (must not escape)

## Vulnerability Mapping

- **CVE-2024-0402**: Path traversal if boundary checks are bypassed on this surface.
