---
id: PRJ-GL-TAGS-FEED-ANON-001
title: Tags/Release Feeds (Anonymous Viewer)
viewer_context:
  viewer: C-GL-USER
  role_tags:
  - anonymous
surfaces:
- ref: EP-GL-FEED-WEB-READ
- ref: EP-GL-FEED-RSS-READ
- ref: EP-GL-FEED-API-READ
- ref: EP-GL-RSS-WEB-ACTIVITY
status: DRAFT
assumptions:
  invariants:
  - INV-GL-EMAIL-VISIBILITY-ENFORCED
  - INV-GL-FEED-RESPECTS-PRIVACY
---

## Viewer Context
- viewer: C-GL-USER (anonymous)
- role_tags: [anonymous]

## Surfaces (Exposure Maps)
- [[EP-GL-FEED-WEB-READ]]
- [[EP-GL-FEED-RSS-READ]]
- [[EP-GL-FEED-API-READ]]
- [[EP-GL-RSS-WEB-ACTIVITY]]

## Tangible Access Locations

```yaml
tangible_locations:
  - ep_ref: EP-GL-FEED-WEB-READ
    kind: web_url
    web_url_template: "https://{host}/{namespace}/{project}/-/tags?format=atom"
    example_urls:
      - "https://gitlab.example.com/gitlab-org/gitlab/-/tags?format=atom"

  - ep_ref: EP-GL-FEED-RSS-READ
    kind: web_url
    web_url_template: "https://{host}/{namespace}/{project}/-/tags.rss"
    example_urls:
      - "https://gitlab.example.com/gitlab-org/gitlab/-/tags.rss"

  - ep_ref: EP-GL-FEED-API-READ
    kind: api_url
    web_url_template: "https://{host}/api/v4/projects/{project_id}/releases.atom"
    example_urls:
      - "https://gitlab.example.com/api/v4/projects/278964/releases.atom"

  - ep_ref: EP-GL-RSS-WEB-ACTIVITY
    kind: web_url
    web_url_template: "https://{host}/{namespace}/{project}/activity.atom"
    example_urls:
      - "https://gitlab.example.com/gitlab-org/gitlab/activity.atom"
```

## Required Invariants (SSOT)
- INV-GL-EMAIL-VISIBILITY-ENFORCED
- INV-GL-FEED-RESPECTS-PRIVACY

## Expected Visibility (high level; logic lives in invariants)
- MUST NOT emit C-GL-USER.email unless email visibility permits for this viewer context.
- MUST NOT leak email via derived fields (e.g., avatar derived from email) when email is not visible.

## Vulnerability Mapping
- CVE-2023-5612: feed surfaces disclosed private email to anonymous viewers when privacy checks were bypassed.

## Related Projections
- PRJ-GL-TAGS-FEED-AUTH-001 (future: authenticated viewer variants)
