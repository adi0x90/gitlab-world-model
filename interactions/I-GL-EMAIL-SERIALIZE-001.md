---
id: I-GL-EMAIL-SERIALIZE-001
name: RSS Feed Serializes Email to XML
from_concept: C-GL-RSS-FEED
to_concept: C-GL-PRIVACY-SETTING
action: READ
description: >
  During RSS feed generation, the serializer decides whether to include author
  email addresses in XML output. This decision MUST respect the author's privacy
  settings to prevent unauthorized email disclosure.
entry_points:
- EP-GL-RSS-API-GENERATE
- EP-GL-USER-API-READ
data_flow:
- mode: READ
  concept: C-GL-USER
  attribute: email
  notes: Author email address. Sensitive — disclosure governed by privacy settings.
- mode: READ
  concept: C-GL-USER
  attribute: username
  notes: Author username for the author element name field.
- mode: READ
  concept: C-GL-PRIVACY-SETTING
  attribute: email_visibility
  notes: Author's privacy setting governing email disclosure. CRITICAL check.
- mode: CREATE
  concept: C-GL-RSS-FEED
  attribute: author_xml
  notes: Serialized author XML element. Email included only if visibility permits.
trust:
  user_input:
    - "requester_context (who is viewing the feed — authenticated user, anonymous, admin)"
  validation_points:
    - "Privacy setting lookup for each author before email serialization"
    - "Fail-closed: exclude email if privacy lookup fails"
  output_encoding:
    - "All values XML-escaped before inclusion in feed output"
key_transformations:
  - type: CREATE
    description: >
      Author email address conditionally included in the serialized XML author
      element based on a per-author privacy setting lookup; the privacy check
      determines field presence before any output is written.
pre_invariants:
- INV-GL-PRIVACY-SETTING-EXISTS
- INV-GL-REQUESTER-CONTEXT-KNOWN
post_invariants:
- INV-GL-EMAIL-VISIBILITY-ENFORCED
- INV-GL-PRIVACY-SETTING-CONSISTENT
- INV-GL-FEED-XML-ESCAPE
error_responses:
- code: 500
  condition: Privacy setting lookup fails
  response_body: "Failed to check privacy settings"
  related_invariant: INV-GL-PRIVACY-SETTING-EXISTS
security_insights:
  red_flags:
    - "Direct model serialization bypasses privacy filtering"
    - "Cached feed data may have different privacy contexts than current viewer"
  assumptions:
    - "Privacy check happens at serialization time, not just query time"
    - "Fail-closed: email excluded if privacy lookup fails"
  gaps:
    - "Feed caching must be viewer-context-aware or disable caching for privacy-sensitive fields"
status: ACTIVE
---

## Security Notes

The serializer included `author.email` in the XML without checking the author's
`emailVisibility` privacy setting — the root cause of email disclosure at this
boundary.

Key principle: NEVER serialize database models directly to output. Always use
view models/presenters that apply privacy filtering. The privacy check must
happen at serialization time, not just at query time, because cached data may
have different privacy contexts.
