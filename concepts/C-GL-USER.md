---
id: C-GL-USER
name: User Identity
status: ACTIVE
version: 1.0.0
archetype: Actor/Principal
promise: 'A User represents an authenticated identity in GitLab with specific permissions,
  roles, and privacy settings that govern what actions they can perform and what information
  is visible about them.

  '
attributes:
- name: user_id
  type: string
  description: Unique identifier for the user account
  sensitive: false
- name: username
  type: string
  description: Public handle (e.g., "@alice")
  sensitive: false
- name: email
  type: string
  description: Primary email address
  sensitive: true
- name: email_visibility
  type: enum
  enum_values:
  - public
  - private
  - project_members
  description: Who can see the user's email address
  sensitive: false
- name: display_name
  type: string
  description: Full name shown in UI
  sensitive: false
- name: status
  type: enum
  enum_values:
  - active
  - blocked
  - pending
  - deactivated
  description: Account status
  sensitive: false
- name: role
  type: enum
  enum_values:
  - admin
  - user
  - external
  description: Global role
  sensitive: false
- name: bio
  type: string
  description: User-provided biography text
  sensitive: false
- name: is_admin
  type: boolean
  description: Whether user has admin privileges
  sensitive: false
- name: email_confirmed
  type: boolean
  description: Whether email has been verified
  sensitive: false
- name: userId
  type: string
  description: Unique identifier for the user account
  sensitive: false
- name: emailVisibility
  type: enum
  description: Who can see the user's email address
  sensitive: false
- name: displayName
  type: string
  description: Full name shown in UI
  sensitive: false
- name: isAdmin
  type: boolean
  description: Whether user has admin privileges
  sensitive: false
- name: emailConfirmed
  type: boolean
  description: Whether email has been verified
  sensitive: false
invariants:
- INV-GL-EMAIL-VISIBILITY-ENFORCED
- INV-GL-USERNAME-CHARSET
- INV-GL-USER-DATA-HTML-ENCODED
entry_points:
- EP-GL-USER-API-BLOCK
- EP-GL-USER-API-CREATE
- EP-GL-USER-API-DELETE
- EP-GL-USER-API-READ
- EP-GL-USER-API-UNBLOCK
- EP-GL-USER-API-UPDATE
- EP-GL-USER-WEB-CREATE
- EP-GL-USER-WEB-LOGIN
---

## Atomicity
Atomic

## States [*1]
- name: active
  description: Normal operational state
- name: blocked
  description: Suspended account
- name: pending
  description: Awaiting verification
- name: deactivated
  description: Self-deactivated account

## Security Investigation Candidates

- Email disclosure through API endpoints ignoring emailVisibility setting
- Username enumeration via timing attacks or error messages
- Privilege escalation by manipulating role/isAdmin during registration
- Account takeover via email change without verification
- Bypassing blocked status to perform actions
- Information disclosure via lastActivityAt tracking
- HTML/XSS injection via username, displayName, or bio fields
- IDOR accessing other users' private profile data
- Mass user enumeration via predictable userId sequences

## Notes

User is the fundamental actor concept in GitLab - every action traces back to a userId.
CVE-2023-5612 exposed user email addresses in RSS feeds despite privacy settings.
CVE-2023-5933 allowed HTML injection via username field affecting multiple UI contexts.
User privacy settings (emailVisibility) are critical security boundaries that must be
enforced consistently across all entry points (API, UI, feeds, notifications). The username
field is particularly security-sensitive as it appears in many contexts (commits, comments,
@mentions) and may be rendered as HTML.

## Comments
[*1]: Should include more precise defn of what's in the state -- which attribute is it related to
