---
id: PRJ-GL-BLOB-VIEW-ANON-001
title: Blob Viewer Render (Anonymous Viewer)
viewer_context:
  viewer: C-GL-USER
  role_tags:
  - anonymous
surfaces:
- ref: EP-GL-VIEWER-WEB-RENDER
status: DRAFT
assumptions:
  invariants:
  - INV-GL-BLOB-SIZE-LIMITED
  - INV-GL-PARSE-TIME-BOUNDED
  - INV-GL-REGEX-NO-CATASTROPHIC-BACKTRACK
---

## Viewer Context
- viewer: C-GL-USER (anonymous)
- role_tags: [anonymous]

## Surfaces (Exposure Maps)
- [[EP-GL-VIEWER-WEB-RENDER]]

## Tangible Access Locations

```yaml
tangible_locations:
  - ep_ref: EP-GL-VIEWER-WEB-RENDER
    kind: web_url
    web_url_template: "https://{host}/{namespace}/{project}/-/blob/{ref}/{file_path}"
    example_urls:
      - "https://gitlab.com/gitlab-org/gitlab/-/blob/master/Cargo.toml"
      - "https://gitlab.example.com/company/project/-/blob/main/package.json"
```

## Required Invariants (SSOT)
- INV-GL-BLOB-SIZE-LIMITED
- INV-GL-PARSE-TIME-BOUNDED
- INV-GL-REGEX-NO-CATASTROPHIC-BACKTRACK

## Vulnerability Mapping
- CVE-2023-6159: ReDoS in Cargo.toml parsing triggered through rendering.
