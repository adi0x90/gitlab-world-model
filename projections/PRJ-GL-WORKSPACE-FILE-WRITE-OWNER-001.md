---
id: PRJ-GL-WORKSPACE-FILE-WRITE-OWNER-001
title: Workspace File Write (Workspace Owner)
viewer_context:
  viewer: C-GL-USER
  role_tags:
  - authenticated
  - workspace_owner
surfaces:
- ref: EP-GL-WORKSPACE-API-WRITE
- ref: EP-GL-WORKSPACE-IDE-WRITE
status: DRAFT
assumptions:
  invariants:
  - INV-GL-PATH-CANONICAL
  - INV-GL-PATH-NO-TRAVERSAL
  - INV-GL-WORKSPACE-BOUNDARY
---

## Viewer Context
- viewer: C-GL-USER (authenticated)
- role_tags: [authenticated, workspace_owner]

## Surfaces (Exposure Maps)
- [[EP-GL-WORKSPACE-API-WRITE]]
- [[EP-GL-WORKSPACE-IDE-WRITE]]

## Tangible Access Locations

```yaml
tangible_locations:
  - ep_ref: EP-GL-WORKSPACE-API-WRITE
    kind: api_url
    web_url_template: "https://{host}/api/v4/workspaces/{workspace_id}/files"
    example_urls:
      - "https://gitlab.com/api/v4/workspaces/abc123/files"

  - ep_ref: EP-GL-WORKSPACE-IDE-WRITE
    kind: web_url
    web_url_template: "https://{host}/-/ide/project/{namespace}/{project}/blob/{branch}/{file_path}"
    example_urls:
      - "https://gitlab.com/-/ide/project/gitlab-org/gitlab/blob/master/README.md"
```

## Required Invariants (SSOT)
- INV-GL-PATH-NO-TRAVERSAL
- INV-GL-PATH-CANONICAL
- INV-GL-WORKSPACE-BOUNDARY

## Vulnerability Mapping
- CVE-2024-0402: path traversal via file_path escaping workspace boundary.
