---
id: EP-GL-PROFILE-WEB-RENDER
title: User Identity Render (Multiple Web Contexts)
owner_concept: C-GL-USER-PROFILE
method: GET
path: '(multiple contexts: comments, @mentions, commits)'
action: READ
auth_required: false
status: DRAFT
tangible_locations:
- kind: web_url
  notes: User identity rendered inline wherever users are referenced
  example_contexts:
  - 'Issue comments: https://{host}/{namespace}/{project}/-/issues/{iid}'
  - 'MR discussions: https://{host}/{namespace}/{project}/-/merge_requests/{iid}'
  - 'Commit author: https://{host}/{namespace}/{project}/-/commit/{sha}'
  - '@mentions: any page with rendered markdown'
attacker_controlled_inputs:
- C-GL-USER.username (attacker-controlled for attacker-owned accounts)
- C-GL-USER.displayName
- C-GL-USER.bio
exposes:
- ref: C-GL-USER.username
  exposure_mode: DISCLOSE
  notes: Rendered into HTML/attribute/JS/URL contexts depending on page
- ref: C-GL-USER.displayName
  exposure_mode: DISCLOSE
governed_by_invariants:
- INV-GL-USER-DATA-HTML-ENCODED
- INV-GL-CSP-NO-INLINE
---

## Vulnerability Mapping

- **CVE-2023-5933**: Stored XSS if output encoding is inconsistent across contexts.
