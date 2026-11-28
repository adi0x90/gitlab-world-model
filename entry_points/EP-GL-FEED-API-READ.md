---
id: EP-GL-FEED-API-READ
title: Releases Feed (Atom API)
owner_concept: C-GL-TAGS-FEED
method: GET
path: /api/v4/projects/{project_id}/releases.atom
action: READ
auth_required: false
status: DRAFT
tangible_locations:
- kind: atom_feed
  web_url_template: https://{host}/api/v4/projects/{project_id}/releases.atom
  example_urls:
  - https://gitlab.example.com/api/v4/projects/278964/releases.atom
attacker_controlled_inputs:
- project_id
exposes:
- ref: C-GL-TAG.name
  exposure_mode: DISCLOSE
- ref: C-GL-TAG.release_notes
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
description: Retrieve Atom feed for project releases
---

## Vulnerability Mapping

- **CVE-2023-5612**: Any Atom/RSS surface that emits author email must be gated by email visibility settings.
