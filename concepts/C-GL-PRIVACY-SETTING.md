---
id: C-GL-PRIVACY-SETTING
name: User Privacy Configuration
status: ACTIVE
version: 1.0.0
archetype: Configuration/Policy
promise: A Privacy Setting defines user preferences for information visibility, controlling
  what personal data (email, activity, profile) is exposed to different audiences
  while being enforced consistently across all GitLab features.
attributes:
- name: settingId
  type: string
  description: Unique identifier for the setting
  sensitive: false
- name: userId
  type: string
  description: User this setting belongs to
  sensitive: false
- name: settingType
  type: enum
  description: Type of privacy setting
  sensitive: false
- name: visibility
  type: enum
  description: Who can see the information
  sensitive: false
- name: allowedUsers
  type: array
  description: Specific userIds allowed when visibility = specific_users
  sensitive: false
- name: inheritFromGlobal
  type: boolean
  description: Whether to use instance-wide defaults
  sensitive: false
entry_points:
- EP-GL-PRIVACY-API-ADMIN-OVERRIDE
- EP-GL-PRIVACY-API-CHECK
- EP-GL-PRIVACY-API-READ
- EP-GL-PRIVACY-API-UPDATE
- EP-GL-PRIVACY-WEB-UPDATE
---

## Atomicity
Atomic (single configuration value)

## States
- name: active
  description: Setting is in effect
- name: overridden_by_admin
  description: Admin has forced a value
- name: disabled
  description: Setting is not enforced

## Security Investigation Candidates
- Privacy bypass via API endpoints not checking settings
- Cached data exposure ignoring current privacy settings
- Feed/syndication endpoints leaking private information
- Search indexing exposing private profile data
- Webhook payloads including private user details
- GraphQL queries returning data regardless of privacy settings
- Activity feeds exposing private contribution patterns
- Email harvesting via @mentions or notifications
- Privacy setting modification by non-owner
- Inconsistent enforcement between UI and API
- Git commit metadata bypassing privacy settings
- Export features including private data

## Notes
Privacy Setting is the policy configuration layer that controls information disclosure. CVE-2023-5612 was a privacy bypass where the Tags Feed exposed user emails despite emailVisibility being set to private. The root cause was that the feed generation code path did not call the privacy check function before including the <author><email> element. This highlights the key challenge: privacy settings are useless if not enforced at EVERY data exposure point. GitLab has multiple exposure vectors (UI, REST API, GraphQL, Git protocol, RSS feeds, webhooks, exports, search) and privacy must be checked consistently across all of them. The settingType attribute covers different privacy dimensions: email visibility, activity tracking, profile information, and contribution graphs. Each may have different default values and enforcement requirements.
