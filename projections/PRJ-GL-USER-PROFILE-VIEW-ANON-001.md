---
id: PRJ-GL-USER-PROFILE-VIEW-ANON-001
title: User Profile Page (Anonymous Viewer)
viewer_context:
  viewer: C-GL-USER
  role_tags:
  - anonymous
surfaces:
- ref: EP-GL-PROFILE-WEB-READ
- ref: EP-GL-PROFILE-WEB-RENDER
status: DRAFT
assumptions:
  invariants:
  - INV-GL-CSP-NO-INLINE
  - INV-GL-EMAIL-VISIBILITY-ENFORCED
  - INV-GL-USER-DATA-HTML-ENCODED
---

## Viewer Context
- viewer: C-GL-USER (anonymous)
- role_tags: [anonymous]

## Surfaces (Exposure Maps)
- [[EP-GL-PROFILE-WEB-READ]]
- [[EP-GL-PROFILE-WEB-RENDER]]

## Tangible Access Locations

```yaml
tangible_locations:
  - ep_ref: EP-GL-PROFILE-WEB-READ
    kind: web_url
    web_url_template: "https://{host}/{username}"
    example_urls:
      - "https://gitlab.com/sytse"
      - "https://gitlab.example.com/alice"

  - ep_ref: EP-GL-PROFILE-WEB-RENDER
    kind: web_url
    notes: "User identity embedded in multiple page types"
    example_contexts:
      - issue_comments: "https://{host}/{namespace}/{project}/-/issues/{iid}"
      - mr_discussions: "https://{host}/{namespace}/{project}/-/merge_requests/{iid}"
      - commit_author: "https://{host}/{namespace}/{project}/-/commit/{sha}"
```

## Required Invariants (SSOT)
- INV-GL-USER-DATA-HTML-ENCODED
- INV-GL-CSP-NO-INLINE
- INV-GL-EMAIL-VISIBILITY-ENFORCED

## Vulnerability Mapping
- CVE-2023-5933: stored XSS via username rendering in HTML contexts.
