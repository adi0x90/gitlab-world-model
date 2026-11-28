---
id: PRJ-GL-USER-EMAIL-ANON-001
title: User Email Visibility (Anonymous Viewer)
viewer_context:
  viewer: C-GL-USER
  role_tags:
  - anonymous
surfaces:
- ref: EP-GL-PROFILE-WEB-READ
- ref: EP-GL-FEED-RSS-READ
- ref: EP-GL-FEED-API-READ
- ref: EP-GL-RSS-WEB-ACTIVITY
status: DRAFT
assumptions:
  invariants:
  - INV-GL-EMAIL-VISIBILITY-ENFORCED
---

## Viewer Context
- viewer: C-GL-USER (anonymous)
- role_tags: [anonymous]

## Surfaces (Exposure Maps)
- [[EP-GL-PROFILE-WEB-READ]]
- [[EP-GL-FEED-RSS-READ]]
- [[EP-GL-FEED-API-READ]]
- [[EP-GL-RSS-WEB-ACTIVITY]]

## Tangible Access Locations

```yaml
tangible_locations:
  - ep_ref: EP-GL-PROFILE-WEB-READ
    kind: web_url
    web_url_template: "https://{host}/{username}"
    example_urls:
      - "https://gitlab.com/sytse"
      - "https://gitlab.example.com/alice"

  - ep_ref: EP-GL-FEED-RSS-READ
    kind: rss_feed
    web_url_template: "https://{host}/{namespace}/{project}/-/tags.rss"
    example_urls:
      - "https://gitlab.com/gitlab-org/gitlab/-/tags.rss"
    notes: "Contains <author> element with committer email"

  - ep_ref: EP-GL-FEED-API-READ
    kind: atom_feed
    web_url_template: "https://{host}/api/v4/projects/{id}/releases.atom"
    example_urls:
      - "https://gitlab.com/api/v4/projects/278964/releases.atom"
    notes: "Contains author information in release entries"

  - ep_ref: EP-GL-RSS-WEB-ACTIVITY
    kind: rss_feed
    web_url_template: "https://{host}/{username}.atom"
    example_urls:
      - "https://gitlab.com/sytse.atom"
    notes: "User activity feed may contain email in various contexts"
```

## Attributes Under Projection

```yaml
projected_attributes:
  - concept_ref: C-GL-USER
    attribute: email
    expected_visibility: conditional
    condition: "user.email_visibility = 'public'"
    rationale: |
      Email should only be visible when user has explicitly set their
      email visibility to public. Anonymous viewers should never see
      private emails regardless of the surface accessed.
```

## Required Invariants (SSOT)
- INV-GL-EMAIL-VISIBILITY-ENFORCED

## Cross-Surface Consistency Requirement

All surfaces in this projection MUST enforce INV-GL-EMAIL-VISIBILITY-ENFORCED
identically. If Web surface hides private email, RSS/Atom feeds MUST also
hide private email.

## Vulnerability Mapping
- CVE-2023-5612: Private email disclosure via RSS/Atom feeds where
  INV-GL-EMAIL-VISIBILITY-ENFORCED was enforced on Web but not on feeds.

## Security Investigation Questions
1. Does RSS feed generation respect user.email_visibility setting?
2. Does Atom feed generation respect user.email_visibility setting?
3. Are there other serialization paths that include email without checking?
4. Is there caching that might serve stale email visibility state?
