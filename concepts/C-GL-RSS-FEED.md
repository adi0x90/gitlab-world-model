---
id: C-GL-RSS-FEED
name: RSS/Atom Feed
status: ACTIVE
version: 1.0.0
archetype: Aggregation/Syndication
promise: 'An RSS Feed provides syndicated content updates that must respect the same
  access control and privacy settings as the web UI, ensuring sensitive data like
  private email addresses are not exposed through alternative rendering paths.

  '
attributes:
- name: feed_url
  type: string
  description: URL to access the feed
  sensitive: false
- name: feed_type
  type: enum
  enum_values:
  - rss
  - atom
  description: Feed format
  sensitive: false
- name: scope
  type: enum
  enum_values:
  - user
  - project
  - group
  - global
  description: What content the feed covers
  sensitive: false
- name: private_token
  type: string
  description: Authentication token for private feeds
  sensitive: true
- name: viewer
  type: string
  description: User requesting the feed (if authenticated)
  sensitive: false
- name: feedId
  type: string
  description: Unique identifier for the feed
  sensitive: false
- name: feedType
  type: enum
  description: Type of feed
  sensitive: false
- name: sourceId
  type: string
  description: Entity this feed represents (projectId, userId, groupId)
  sensitive: false
- name: sourceType
  type: enum
  description: Type of source
  sensitive: false
- name: format
  type: enum
  description: Feed format
  sensitive: false
- name: authRequired
  type: boolean
  description: Whether feed requires authentication token
  sensitive: false
- name: feedToken
  type: string
  description: Private token for authenticated feed access
  sensitive: true
- name: includeAuthorInfo
  type: boolean
  description: Whether to include author details
  sensitive: false
invariants:
- INV-GL-FEED-RESPECTS-PRIVACY
- INV-GL-EMAIL-VISIBILITY-ENFORCED
entry_points:
- EP-GL-FEED-ISSUES
- EP-GL-FEED-PROJECT-COMMITS
- EP-GL-FEED-PROJECT-TAGS
- EP-GL-FEED-USER-ACTIVITY
- EP-GL-RSS-API-GENERATE
- EP-GL-RSS-API-ISSUES
- EP-GL-RSS-API-REVOKE
- EP-GL-RSS-API-TOKEN
- EP-GL-RSS-WEB-ACTIVITY
---

## Atomicity
Composite (aggregates multiple entries from various sources)

## States
N/A (feeds are dynamically generated on request)

## Security Investigation Candidates
- Email disclosure in feed entries ignoring emailVisibility settings
- Private project data leaking through public feed endpoints
- Feed content bypassing authorization checks present in web UI
- Token exposure allowing unauthorized feed access
- PII in commit metadata exposed through commit feeds
- Email disclosure in <author> element ignoring user privacy settings
- Private project information leaked in public group feeds
- Feed token granting broader access than intended (IDOR)
- XML injection via unsanitized entry content (titles, descriptions)
- XXE attacks if feed consumers parse with entity expansion enabled
- Authentication bypass accessing feeds without valid token
- Feed token bruteforcing or enumeration
- SSRF via subscriber callback URLs
- Information disclosure via feed metadata (entry counts, timestamps)
- Cross-feed data leakage in aggregated feeds
- Token reuse across different feed types

## Notes
RSS Feed is the general syndication mechanism for all GitLab content types. CVE-2023-5612 was an email disclosure vulnerability in the Tags Feed (C-GL-TAGS-FEED) where author email addresses appeared in feed entries despite users having set their emailVisibility to private. The root cause was that feed generation did not check C-GL-USER.emailVisibility before including the <author><email> element. This concept (C-GL-RSS-FEED) is the generic feed mechanism, while C-GL-TAGS-FEED is a specific instantiation for project tags/releases. All feed types must enforce the same privacy invariants. The feedToken attribute provides a way to access private feeds without full authentication, but this creates a bearer token that must be protected and scoped appropriately.
