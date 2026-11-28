---
id: PRJ-GL-USER-PROFILE-UPDATE-SELF-001
title: User Profile Update (Self / Authenticated)
viewer_context:
  viewer: C-GL-USER
  role_tags:
  - authenticated
  - self
surfaces:
- ref: EP-GL-PROFILE-WEB-UPDATE
status: DRAFT
assumptions:
  invariants:
  - INV-GL-USER-DATA-HTML-ENCODED
  - INV-GL-USERNAME-CHARSET
  - INV-GL-USERNAME-NO-MARKUP
---

## Viewer Context
- viewer: C-GL-USER (authenticated, self)
- role_tags: [authenticated, self]

## Surfaces (Exposure Maps)
- [[EP-GL-PROFILE-WEB-UPDATE]]

## Tangible Access Locations

```yaml
tangible_locations:
  - ep_ref: EP-GL-PROFILE-WEB-UPDATE
    kind: web_url
    web_url_template: "https://{host}/-/profile"
    example_urls:
      - "https://gitlab.com/-/profile"
```

## Required Invariants (SSOT)
- INV-GL-USER-DATA-HTML-ENCODED
- INV-GL-USERNAME-CHARSET
- INV-GL-USERNAME-NO-MARKUP

## Vulnerability Mapping
- CVE-2023-5933 injection point: attacker-controlled username enters persistence on this surface.
