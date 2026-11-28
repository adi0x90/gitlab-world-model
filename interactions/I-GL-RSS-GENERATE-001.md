---
id: I-GL-RSS-GENERATE-001
name: RSS Feed Generator Creates XML Feed
from_concept: C-GL-RSS-FEED
to_concept: C-GL-TAG
action: READ
description: >
  The RSS feed generator creates XML syndication feeds for project tags, releases,
  and activity. The generator must respect user privacy settings when including
  author information in feed entries.
entry_points:
- EP-GL-FEED-WEB-READ
- EP-GL-RSS-WEB-ACTIVITY
- EP-GL-FEED-API-READ
data_flow:
- mode: READ
  concept: C-GL-TAG
  attribute: tag_entries
  notes: Tag/release items for the feed source.
- mode: READ
  concept: C-GL-USER
  attribute: author_info
  notes: Author user data for each feed item.
- mode: READ
  concept: C-GL-PRIVACY-SETTING
  attribute: email_visibility
  notes: Per-author privacy setting. CRITICAL — must be checked before serialization.
- mode: CREATE
  concept: C-GL-RSS-FEED
  attribute: feed_xml
  notes: Complete RSS/Atom XML feed with privacy-filtered author fields.
trust:
  user_input:
    - "source_id from URL params"
    - "feed_format from request (rss2, atom)"
    - "requester auth context (authenticated, anonymous, feed token)"
  validation_points:
    - "Source access check (requester can access project/user/group)"
    - "Privacy setting check for EVERY author before email serialization"
  output_encoding:
    - "All values XML-escaped before inclusion in feed"
key_transformations:
  - type: CREATE
    description: >
      Tag entries and privacy-filtered author data serialized into a complete
      RSS/Atom XML feed; per-author email_visibility is evaluated for every
      entry before the author element is written to the output.
pre_invariants:
- INV-GL-FEED-SOURCE-VISIBLE
- INV-GL-FEED-FORMAT-VALID
post_invariants:
- INV-GL-FEED-RESPECTS-PRIVACY
- INV-GL-FEED-XML-ESCAPE
- INV-GL-FEED-AUTH-REQUIRED
error_responses:
- code: 404
  condition: Feed source not found or not accessible
  response_body: "Feed not found"
  related_invariant: INV-GL-FEED-SOURCE-VISIBLE
- code: 401
  condition: Private feed requires authentication
  response_body: "Authentication required"
  related_invariant: INV-GL-FEED-AUTH-REQUIRED
- code: 406
  condition: Unsupported feed format requested
  response_body: "Unsupported feed format"
  related_invariant: INV-GL-FEED-FORMAT-VALID
security_insights:
  red_flags:
    - "Feed generator did not check privacy settings before including email in author element"
    - "Privacy must be enforced at EVERY data export boundary (web, API, GraphQL, RSS, webhooks)"
  assumptions:
    - "View model or presenter layer filters private fields based on viewer context"
    - "Feed tokens are bearer tokens — treated as secrets, scoped to specific feeds"
status: ACTIVE
---

## Security Notes

The feed generator retrieved author information without checking the author's
privacy settings before including email in the `<author><email>` element — the
root pattern for email disclosure at feed generation boundaries. The fix requires
checking `C-GL-PRIVACY-SETTING.emailVisibility` for EVERY author before
serialization. Privacy must be enforced at every data export boundary — web UI,
REST API, GraphQL, RSS feeds, webhooks, and exports.
