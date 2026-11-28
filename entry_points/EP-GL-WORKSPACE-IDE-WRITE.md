---
id: EP-GL-WORKSPACE-IDE-WRITE
title: Workspace File Write (Web IDE)
owner_concept: C-GL-WORKSPACE
method: POST
path: /-/ide/project/{namespace}/{project}/blob/{branch}/{file_path}
action: CREATE
auth_required: true
status: DRAFT
tangible_locations:
- kind: web_url
  web_url_template: https://{host}/-/ide/project/{namespace}/{project}/blob/{branch}/{file_path}
  example_urls:
  - https://gitlab.com/-/ide/project/gitlab-org/gitlab/blob/master/README.md
  - https://gitlab.example.com/-/ide/project/company/project/blob/main/src/app.js
parameters:
- name: namespace
  type: path
  required: true
- name: project
  type: path
  required: true
- name: branch
  type: path
  required: true
- name: file_path
  type: path
  required: true
- name: content
  type: body
  required: true
attacker_controlled_inputs:
- file_path (route param)
- content (editor payload)
governed_by_invariants:
- INV-GL-PATH-NO-TRAVERSAL
- INV-GL-PATH-CANONICAL
- INV-GL-WORKSPACE-BOUNDARY
description: Create/edit file via Web IDE
---

## Security Side Effects

- Filesystem write within workspace/repository scope (must not escape boundary)

## Vulnerability Mapping

- **CVE-2024-0402** class: Path traversal if boundary checks are bypassed on this surface.
