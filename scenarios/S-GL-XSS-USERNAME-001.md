---
id: S-GL-XSS-USERNAME-001
title: Stored Cross-Site Scripting via Unsanitized Username
status: DRAFT
hypothesis: 'Username fields may not be properly HTML-encoded when rendered across
  all UI contexts, allowing stored XSS through malicious usernames that execute when
  displayed in profile pages, commit logs, issue comments, and other contexts.

  '
targeted_invariants:
- INV-GL-USERNAME-CHARSET
- INV-GL-USER-DATA-HTML-ENCODED
attack_vector:
  anchor:
    type: entry_point
    ref: EP-GL-USER-API-UPDATE
    description: PUT /api/v4/users/{user_id}
  manipulation:
    type: mutate_param
    details: 'Replace legitimate username with XSS payloads: <script>alert(1)</script>,
      <img src=x onerror=alert(1)>, <svg/onload=alert(''XSS'')>, event handler payloads,
      and context-breaking payloads for attribute/JS/URL contexts.

      '
expected_outcome:
  if_vulnerable: 'JavaScript executes when viewing page with attacker''s username.
    Attacker can extract cookies/tokens, perform actions as victim, inject phishing
    content.

    '
  if_secure: 'Username HTML-encoded in response (&lt;script&gt;). Browser renders
    as text. CSP blocks inline script execution. Audit logs record XSS attempt.

    '
---

## Targets

- **Concepts**: C-GL-USER, C-GL-USER-PROFILE
- **Entry Points**: EP-GL-USER-API-UPDATE, EP-GL-USER-WEB-CREATE

## Payloads

**Basic XSS:**
- `<script>alert(document.domain)</script>`
- `<img src=x onerror=alert(1)>`
- `<svg/onload=alert('XSS')>`

**Event handlers:**
- `<body onload=alert(1)>`
- `<input onfocus=alert(1) autofocus>`
- `<details open ontoggle=alert(1)>`

**Context-breaking:**
- `" onclick="alert(1)` (attribute context)
- `'; alert(1); //` (JavaScript context)
- `javascript:alert(1)` (URL context)

## Affected Rendering Contexts

- Profile pages
- Commit history
- Issue comments
- Merge requests
- Search results
- @mentions

## Negative Sequence

1. User authenticates successfully
2. User updates profile with username containing XSS payload
3. **SKIP**: Input validation rejecting HTML/script content
4. Username stored in database without sanitization
5. Other user views page where malicious username displayed
6. **SKIP**: Output encoding during HTML rendering
7. Browser receives unencoded username in HTML response
8. Browser parses and executes malicious script
9. Script runs with victim's session context

## Notes

Stored XSS persists in database and affects all users who view the attacker's
username. Defense requires both input validation (charset restriction) and
output encoding (context-aware HTML encoding).

