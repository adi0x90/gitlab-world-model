---
id: EP-GL-PROFILE-WEB-UPDATE
title: User Profile Update (Web)
owner_concept: C-GL-USER-PROFILE
method: PUT
path: /-/profile
action: UPDATE
auth_required: true
status: DRAFT
tangible_locations:
- kind: web_url
  web_url_template: https://{host}/-/profile
  example_urls:
  - https://gitlab.com/-/profile
  - https://gitlab.example.com/-/profile
attacker_controlled_inputs:
- username
- displayName
- bio
governed_by_invariants:
- INV-GL-USER-DATA-HTML-ENCODED
- INV-GL-USERNAME-CHARSET
- INV-GL-USERNAME-NO-MARKUP
---

## Vulnerability Mapping

- **CVE-2023-5933** injection point: attacker-controlled username enters persistence here.
