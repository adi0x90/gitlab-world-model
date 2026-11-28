---
id: EP-GL-FEED-RSS-READ
title: Tags Feed (RSS)
owner_concept: C-GL-TAGS-FEED
method: GET
path: /{namespace}/{project}/-/tags.rss
action: READ
auth_required: false
status: DRAFT
tangible_locations:
- kind: web_url
  web_url_template: https://{host}/{namespace}/{project}/-/tags.rss
  example_urls:
  - https://gitlab.example.com/gitlab-org/gitlab/-/tags.rss
attacker_controlled_inputs:
- namespace
- project
exposes:
- ref: C-GL-TAG.name
  exposure_mode: DISCLOSE
- ref: C-GL-TAG.message
  exposure_mode: DISCLOSE
- ref: C-GL-USER.display_name
  exposure_mode: DISCLOSE
- ref: C-GL-USER.email
  exposure_mode: DISCLOSE
  governed_by_invariants:
  - INV-GL-EMAIL-VISIBILITY-ENFORCED
governed_by_invariants:
- INV-GL-EMAIL-VISIBILITY-ENFORCED
- INV-GL-FEED-RESPECTS-PRIVACY
description: Retrieve RSS feed for project tags
---

## Vulnerability Mapping

- **CVE-2023-5612**: Any RSS surface that emits author email must be gated by email visibility settings.
