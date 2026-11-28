---
id: EP-GL-PROFILE-WEB-READ
title: User Profile Page (Web Read)
owner_concept: C-GL-USER-PROFILE
method: GET
path: /{username}
action: READ
auth_required: false
status: DRAFT
tangible_locations:
- kind: web_url
  web_url_template: https://{host}/{username}
  example_urls:
  - https://gitlab.com/sytse
  - https://gitlab.example.com/alice
attacker_controlled_inputs:
- username (route param)
- profile fields (if attacker owns the profile)
exposes:
- ref: C-GL-USER.username
  exposure_mode: DISCLOSE
- ref: C-GL-USER.displayName
  exposure_mode: DISCLOSE
- ref: C-GL-USER.bio
  exposure_mode: DISCLOSE
- ref: C-GL-USER-PROFILE.avatarUrl
  exposure_mode: DISCLOSE
- ref: C-GL-USER.email
  exposure_mode: DISCLOSE
  governed_by_invariants:
  - INV-GL-EMAIL-VISIBILITY-ENFORCED
  notes: publicEmail only; should be gated
governed_by_invariants:
- INV-GL-USER-DATA-HTML-ENCODED
- INV-GL-EMAIL-VISIBILITY-ENFORCED
- INV-GL-CSP-NO-INLINE
---

## Vulnerability Mapping

- **CVE-2023-5933**: Stored XSS if username is emitted without context-aware encoding.
