---
id: I-GL-COMMIT-QUERY-001
name: Query Commit History
from_concept: C-GL-USER
to_concept: C-GL-COMMIT
action: READ
description: >
  Returns a paginated list of commits for a given ref and optional path filter.
  Commit author fields (name, email, message) are attacker-controlled and must
  be HTML-encoded before rendering. Author attribution to GitLab users is
  resolved by matching commit email to registered accounts.
entry_points:
- EP-GL-REPO-API-COMMIT-READ
- EP-GL-FEED-PROJECT-COMMITS

data_flow:
- mode: READ
  concept: C-GL-MEMBERSHIP
  attribute: access_level
  notes: Access to commit history is gated on project visibility and requester role.
- mode: READ
  concept: C-GL-COMMIT
  attribute: entries
  notes: Paginated commit records with sha, message, author fields.
- mode: READ
  concept: C-GL-USER
  attribute: email
  notes: Commit author email matched against registered user emails for attribution.

trust:
  user_input:
    - "ref from query params (branch, tag, SHA)"
    - "path from query params (filter commits affecting a path)"
    - "page/per_page pagination params (must be bounded)"
  validation_points:
    - "Pagination bounded to prevent DoS via large page requests"
    - "Ref resolved via Git; must not be passed to shell"

key_transformations:
  - type: STATE_CHANGE
    description: >
      Paginated commit list returned; author metadata annotated with linked
      GitLab user profile where email matches.

pre_invariants:
- INV-GL-REPO-READ-AUTHZ
post_invariants:
- INV-GL-REPO-READ-AUTHZ
- INV-GL-HTML-OUTPUT-CONTEXT-ENCODING-ENFORCED

error_responses:
- code: 403
  condition: Requester lacks read access
  response_body: "Access denied"
- code: 404
  condition: Ref does not exist
  response_body: "404 Commit Not Found"

security_insights:
  red_flags:
    - "Commit message and author fields are arbitrary attacker-controlled strings; must be encoded on every render surface"
    - "Author email matching must not disclose private email addresses of attributed users"

status: ACTIVE
---
