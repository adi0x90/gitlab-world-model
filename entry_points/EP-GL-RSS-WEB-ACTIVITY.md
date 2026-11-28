---
id: EP-GL-RSS-WEB-ACTIVITY
title: Activity Feed (Atom)
owner_concept: C-GL-RSS-FEED
method: GET
path: /{namespace}/{project}/activity.atom
action: READ
auth_required: false
status: DRAFT
tangible_locations:
- kind: atom_feed
  web_url_template: https://{host}/{namespace}/{project}/activity.atom
  example_urls:
  - https://gitlab.example.com/gitlab-org/gitlab/activity.atom
attacker_controlled_inputs:
- namespace
- project
exposes:
- ref: C-GL-USER.displayName
  exposure_mode: DISCLOSE
- ref: C-GL-USER.email
  exposure_mode: DISCLOSE
  governed_by_invariants:
  - INV-GL-EMAIL-VISIBILITY-ENFORCED
governed_by_invariants:
- INV-GL-EMAIL-VISIBILITY-ENFORCED
- INV-GL-FEED-RESPECTS-PRIVACY
description: Retrieve project activity feed
---

## Security Notes

Activity entries include author metadata. Email must be gated by visibility settings.
