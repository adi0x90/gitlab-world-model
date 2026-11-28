---
id: C-GL-SESSION
name: Authenticated Session
status: ACTIVE
version: 1.0.0
archetype: State
promise: >
  Represents a server-side session established after successful credential
  verification. The session token is the primary authentication bearer between
  requests; its integrity boundary is the authentication service.
attributes:
- name: session_token
  type: string
  description: Opaque random token stored in a secure, HttpOnly cookie
  sensitive: true
- name: user_id
  type: reference
  description: User the session belongs to
  sensitive: false
- name: created_at
  type: timestamp
  description: When the session was established
  sensitive: false
- name: expires_at
  type: timestamp
  description: When the session token expires
  sensitive: false
- name: ip_address
  type: string
  description: Client IP recorded at session creation
  sensitive: false
- name: remember_me
  type: boolean
  description: Whether a persistent (remember-me) session was requested
  sensitive: false
invariants:
- INV-GL-USER-AUTHENTICATED
- INV-GL-SESSION-TOKEN-SECURE
entry_points:
- EP-GL-USER-WEB-LOGIN
---
