---
id: C-GL-USER-PROFILE
name: User Profile Page with Settings
status: ACTIVE
version: 1.0.0
archetype: View/Presentation
promise: A User Profile displays public information about a user, including their
  username, bio, and activity, with proper sanitization to prevent malicious content
  injection when rendering user-controlled fields.
attributes:
- name: profileId
  type: string
  description: Unique identifier (typically same as userId)
  sensitive: false
- name: userId
  type: string
  description: Associated user account
  sensitive: false
- name: displayName
  type: string
  description: Full name shown on profile
  sensitive: false
- name: username
  type: string
  description: Unique handle (e.g., "@alice")
  sensitive: false
- name: bio
  type: string
  description: User-provided biography/description
  sensitive: false
- name: avatarUrl
  type: string
  description: Profile picture URL
  sensitive: false
- name: websiteUrl
  type: string
  description: Personal website URL
  sensitive: false
- name: organization
  type: string
  description: Company/organization name
  sensitive: false
- name: publicEmail
  type: string
  description: Email to show publicly (if emailVisibility allows)
  sensitive: true
- name: activityVisibility
  type: enum
  description: Who can see user activity
  sensitive: false
entry_points:
- EP-GL-PROFILE-API-READ
- EP-GL-PROFILE-API-UPDATE
- EP-GL-PROFILE-WEB-READ
- EP-GL-PROFILE-WEB-RENDER
- EP-GL-PROFILE-WEB-UPDATE
---

## Atomicity
Composite (aggregates user data, settings, activity)

## States
N/A (profile data mirrors user account)

## Security Investigation Candidates
- HTML injection via username displayed in multiple contexts
- XSS via bio, displayName, or organization fields
- Open redirect via malicious websiteUrl
- JavaScript execution via javascript: or data: URLs in links
- CSRF in profile update operations
- Information disclosure via activity feed ignoring visibility settings
- Username injection in @mention rendering
- Avatar SSRF by uploading image with malicious URL
- Profile enumeration via search functionality
- CSS injection causing clickjacking or phishing overlays

## Notes
User Profile is the presentation layer for User identity, aggregating user data for display in various contexts. CVE-2023-5933 was an HTML injection vulnerability where the username field was not properly sanitized when rendered in profile contexts. Since usernames appear in many places (comments, commit logs, @mentions, assignee lists), a malicious username like `<img src=x onerror=alert(1)>` could trigger XSS across the application. This demonstrates the importance of context-aware output encoding - data that is safe in one context (database) may be dangerous in another (HTML rendering). The username field is particularly high-risk because it appears ubiquitously throughout the UI and is user-controlled. Profile updates should validate and sanitize all fields, especially those rendered as HTML.
