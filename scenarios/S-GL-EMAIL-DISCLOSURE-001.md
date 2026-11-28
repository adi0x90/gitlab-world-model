---
id: S-GL-EMAIL-DISCLOSURE-001
title: Private Email Disclosure via RSS Feed Privacy Bypass
status: DRAFT
hypothesis: 'RSS feed generation may bypass user privacy settings, exposing private
  email addresses through public feeds even when users have configured their email
  as private in profile settings.

  '
targeted_invariants:
- INV-GL-FEED-RESPECTS-PRIVACY
- INV-GL-EMAIL-VISIBILITY-ENFORCED
attack_vector:
  anchor:
    type: entry_point
    ref: EP-GL-FEED-PROJECT-TAGS
    description: GET /{namespace}/{project}/-/tags.atom
  manipulation:
    type: skip_step
    details: 'Access RSS/Atom feed endpoints without authentication to retrieve user
      activity data. Feed generator retrieves user data from database but skips privacy
      setting check before serializing email to XML output.

      '
expected_outcome:
  if_vulnerable: 'Private email address appears in RSS feed XML response in <author>
    or <email> elements. Email can be extracted without authentication despite privacy
    setting.

    '
  if_secure: 'Private email does NOT appear in RSS feed. Feed uses username instead
    of email. Both RSS and Atom formats respect privacy settings consistently.

    '
---

## Targets

- **Concepts**: C-GL-USER, C-GL-RSS-FEED
- **Entry Points**: EP-GL-FEED-USER-ACTIVITY, EP-GL-FEED-PROJECT-COMMITS, EP-GL-FEED-PROJECT-TAGS

## Feed Endpoints to Test

- `/users/{username}.atom`
- `/users/{username}/activity.rss`
- `/{namespace}/{project}/-/commits/{branch}.atom`
- `/{namespace}/{project}/-/tags.atom`

## Vulnerable Output Example

```xml
<rss version="2.0">
  <channel>
    <item>
      <title>User Tag</title>
      <author>private@victim.com</author>  <!-- EXPOSED -->
      <pubDate>Mon, 01 Jan 2024 12:00:00 +0000</pubDate>
    </item>
  </channel>
</rss>
```

## Protected Output Example

```xml
<rss version="2.0">
  <channel>
    <item>
      <title>User Tag</title>
      <author>username</author>  <!-- SAFE -->
      <pubDate>Mon, 01 Jan 2024 12:00:00 +0000</pubDate>
    </item>
  </channel>
</rss>
```

## Negative Sequence

1. User configures email as private in account settings
2. Privacy setting stored: `users.email_public = false`
3. Web UI profile page correctly hides email
4. Unauthenticated user requests RSS feed for user's tags/activity
5. RSS generator retrieves user data from database
6. **SKIP**: Privacy filter checking `email_public` flag
7. User object (including private email) serialized to RSS XML
8. RSS feed returns with private email in author elements
9. Attacker parses XML and extracts private email

## Notes

Alternative rendering paths (RSS, API, exports, webhooks) must enforce identical
authorization rules as the web UI. Common vulnerability: web UI has privacy checks
but feed generators don't. May violate GDPR/CCPA.

