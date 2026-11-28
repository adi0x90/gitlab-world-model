---
id: C-GL-TAGS-FEED
name: RSS Feed for Project Tags/Releases
status: ACTIVE
version: 1.0.0
archetype: Aggregation/Syndication
promise: A Tags Feed provides an RSS/Atom feed of Git tags and releases for a project,
  allowing external subscribers to monitor new versions while respecting privacy settings
  and access controls.
attributes:
- name: feedId
  type: string
  description: Unique identifier for the feed
  sensitive: false
- name: projectId
  type: string
  description: Project this feed represents
  sensitive: false
- name: format
  type: enum
  description: Feed format
  sensitive: false
- name: includeAuthorInfo
  type: boolean
  description: Whether to include author details in entries
  sensitive: false
- name: filterPattern
  type: string
  description: Optional regex to filter tags (e.g., "v*" for version tags)
  sensitive: false
- name: maxEntries
  type: integer
  description: Maximum number of entries to include
  sensitive: false
- name: publiclyAccessible
  type: boolean
  description: Whether feed requires authentication
  sensitive: false
invariants:
- INV-GL-FEED-FIELD-DISCLOSURE-AUTHORIZED
entry_points:
- EP-GL-FEED-API-READ
- EP-GL-FEED-GENERATE
- EP-GL-FEED-RSS-READ
- EP-GL-FEED-WEB-READ
- EP-GL-INTERNAL-TAGS-FEED-SERIALIZE
---

## Atomicity
Composite (aggregates multiple tag/release entries)

## States
N/A (feeds are dynamically generated)

## Security Investigation Candidates
- Email disclosure by including author email despite privacy settings
- Information disclosure from private projects via publicly accessible feeds
- Username enumeration via feed author metadata
- Authentication bypass accessing feeds without credentials
- XML injection via unsanitized tag names or release descriptions
- Rate limit bypass generating feeds repeatedly
- SSRF via subscriber webhook URLs
- Feed poisoning by manipulating tag metadata
- User tracking via feed access patterns

## Notes
Tags Feeds are RSS/Atom syndication endpoints that aggregate Git tags and releases into a subscribable format. CVE-2023-5612 was an email disclosure vulnerability where the feed included author email addresses in the feed entries despite users having set their email visibility to private. This violated the User concept's emailVisibility invariant at the feed generation boundary. RSS/Atom feeds are XML-based and must be carefully generated to avoid injection attacks. The includeAuthorInfo attribute controls whether user details (name, email) appear in <author> elements - this must respect User privacy settings. Feeds can be public or require authentication depending on projectId visibility, making access control critical.
