---
id: C-GL-SSH-KEY
name: SSH Public Key
status: ACTIVE
version: 1.0.0
archetype: Credential
promise: >
  An SSH public key registered by a user for Git authentication over SSH.
  Key format must be validated (RSA, ED25519, ECDSA); fingerprints must be
  globally unique to prevent cross-account key reuse. Private keys are never
  stored by GitLab.
attributes:
- name: key_id
  type: string
  description: Unique key identifier
  sensitive: false
- name: user_id
  type: reference
  description: User who owns the key
  sensitive: false
- name: title
  type: string
  description: User-supplied label for the key
  sensitive: false
- name: key
  type: string
  description: SSH public key material (user-supplied, must be validated)
  sensitive: false
- name: fingerprint
  type: string
  description: Key fingerprint (SHA256) — must be globally unique
  sensitive: false
- name: expires_at
  type: timestamp
  description: Optional expiry date for the key
  sensitive: false
invariants:
- INV-GL-USER-AUTHENTICATED
- INV-GL-SSH-KEY-FORMAT-VALID
entry_points:
- EP-GL-SSH-KEY-API-CREATE
- EP-GL-SSH-KEY-API-DELETE
---
