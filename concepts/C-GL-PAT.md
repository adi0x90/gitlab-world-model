---
id: C-GL-PAT
name: Personal Access Token
status: ACTIVE
version: 1.0.0
archetype: Credential
promise: >
  A user-generated token that authenticates API calls on behalf of a user
  without requiring a password. Scopes limit what the token can do; tokens
  may have an expiry date. The plaintext token value is shown only once at
  creation and never stored — only its hash is persisted.
attributes:
- name: token_id
  type: string
  description: Unique token identifier (not the secret value)
  sensitive: false
- name: user_id
  type: reference
  description: User the token acts on behalf of
  sensitive: false
- name: name
  type: string
  description: User-supplied label for the token
  sensitive: false
- name: scopes
  type: array
  description: Granted API scopes (e.g., api, read_repository)
  sensitive: false
- name: expires_at
  type: timestamp
  description: Optional expiry; tokens without expiry are long-lived
  sensitive: false
- name: last_used_at
  type: timestamp
  description: Timestamp of last use
  sensitive: false
- name: revoked
  type: boolean
  description: Whether the token has been revoked
  sensitive: false
invariants:
- INV-GL-USER-AUTHENTICATED
- INV-GL-PAT-SCOPE-BOUNDED
entry_points:
- EP-GL-PAT-API-CREATE
- EP-GL-PAT-API-REVOKE
- EP-GL-PAT-WEB-CREATE
---
