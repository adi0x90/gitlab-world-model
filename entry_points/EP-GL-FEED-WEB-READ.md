---
id: EP-GL-FEED-WEB-READ
title: Tags Feed (Web / Atom)
owner_concept: C-GL-TAGS-FEED
method: GET
path: /{namespace}/{project}/-/tags?format=atom
action: READ
auth_required: false
status: DRAFT
tangible_locations:
- kind: atom_feed
  web_url_template: https://{host}/{namespace}/{project}/-/tags?format=atom
  example_urls:
  - https://gitlab.example.com/gitlab-org/gitlab/-/tags?format=atom
attacker_controlled_inputs:
- namespace
- project
- format
exposes:
- ref: C-GL-TAG.name
  exposure_mode: DISCLOSE
- ref: C-GL-TAG.message
  exposure_mode: DISCLOSE
- ref: C-GL-TAG.release_notes
  exposure_mode: DISCLOSE
- ref: C-GL-USER.display_name
  exposure_mode: DISCLOSE
- ref: C-GL-USER.email
  exposure_mode: DISCLOSE
  governed_by_invariants:
  - INV-GL-EMAIL-VISIBILITY-ENFORCED
  evidence:
    code_refs:
    - gitlab-16.8.0-vulnerable/app/views/projects/tags/_tag.atom.builder:18
    notes: Writes author email directly to Atom feed
governed_by_invariants:
- INV-GL-EMAIL-VISIBILITY-ENFORCED
- INV-GL-FEED-RESPECTS-PRIVACY
description: Retrieve Atom feed for project tags via web
---

## Evidence (Implementation Anchors)

- `app/controllers/projects/tags_controller.rb:45` - Atom response
- `app/views/projects/tags/_tag.atom.builder:18` - Writes author email
- `app/views/projects/tags/_tag.atom.builder:15` - Avatar derived from email

## Vulnerability Mapping

- **CVE-2023-5612**: Email disclosure when `INV-GL-EMAIL-VISIBILITY-ENFORCED` is bypassed on this surface.
