---
id: I-GL-TAG-FEED-REQUEST-001
name: User Requests Tag/Release RSS Feed
from_concept: C-GL-USER
to_concept: C-GL-RSS-FEED
action: READ
description: >
  A user (authenticated or anonymous) requests an RSS/Atom feed for project
  tags or releases. The request initiates feed generation which must respect
  both project visibility and author privacy settings.
entry_points:
- EP-GL-FEED-WEB-READ
- EP-GL-RSS-WEB-ACTIVITY
- EP-GL-FEED-API-READ
data_flow:
- mode: READ
  concept: C-GL-RSS-FEED
  attribute: project_path
  notes: Project identifier from URL params. Resolves feed source.
- mode: READ
  concept: C-GL-USER
  attribute: requester_session
  notes: Requester authentication context from session cookies (optional for public projects).
- mode: READ
  concept: C-GL-RSS-FEED
  attribute: feed_token
  notes: Bearer token for feed access from query params. Optional — bypasses session auth.
- mode: READ
  concept: C-GL-RSS-FEED
  attribute: accept_header
  notes: Requested feed format from HTTP headers.
- mode: CREATE
  concept: C-GL-RSS-FEED
  attribute: feed_response
  notes: Generated XML feed response with appropriate cache headers.
trust:
  user_input:
    - "project_path from URL params"
    - "feed_token from query params (bearer secret — high sensitivity)"
    - "accept_header from HTTP headers"
  validation_points:
    - "Project visibility check (public OR requester has access)"
    - "Feed token validation if provided (valid, not revoked, scoped to feed)"
    - "Authentication check for private project feeds"
key_transformations:
  - type: CREATE
    description: >
      Authenticated or token-bearing request resolved to an XML feed response
      after project visibility and feed token validation; downstream feed
      generation is responsible for per-author privacy enforcement.
pre_invariants:
- INV-GL-PROJECT-VISIBLE
- INV-GL-FEED-TOKEN-VALID
post_invariants:
- INV-GL-FEED-SOURCE-VISIBILITY
- INV-GL-FEED-AUTHOR-PRIVACY
- INV-GL-FEED-NO-PRIVATE-DATA
error_responses:
- code: 404
  condition: Project not found or not accessible
  response_body: "Project not found"
  related_invariant: INV-GL-PROJECT-VISIBLE
- code: 401
  condition: Private project with no valid authentication
  response_body: "Authentication required"
- code: 403
  condition: Feed token invalid or revoked
  response_body: "Invalid feed token"
  related_invariant: INV-GL-FEED-TOKEN-VALID
security_insights:
  red_flags:
    - "Feed tokens bypass normal authentication — must be treated as bearer secrets"
    - "Entry point for email disclosure via downstream feed generation — vulnerability is in downstream serialization"
  assumptions:
    - "Feed tokens are scoped to specific feeds only"
    - "Rate limiting prevents feed scraping"
    - "Feed access is logged for privacy audit trails"
related_interactions:
  - I-GL-RSS-GENERATE-001
  - I-GL-EMAIL-SERIALIZE-001
  - I-GL-TAGS-FEED-SERIALIZE-AUTHOR-001
status: ACTIVE
---

## Related Artifacts

- **Field-level serialization**: I-GL-TAGS-FEED-SERIALIZE-AUTHOR-001 (per-viewer email visibility enforcement during author field serialization)

## Security Notes

An unauthenticated user can request a public project's tags feed and receive
author emails despite those users having set their email to private. The
disclosure occurs in the downstream I-GL-RSS-GENERATE interaction, not here.
This interaction should enforce: (1) proper authentication for private project
feeds, (2) rate limiting to prevent feed scraping, (3) logging of feed access
for privacy audit trails. Feed tokens are bearer tokens that bypass normal
authentication — they must be treated as secrets and scoped to specific feeds
only.
