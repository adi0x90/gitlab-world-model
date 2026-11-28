---
id: I-GL-SSH-KEY-VALIDATE-001
name: Validate SSH Public Key Format and Fingerprint Uniqueness
from_concept: C-GL-USER
to_concept: C-GL-SSH-KEY
action: READ
description: >
  Before storing an SSH public key, the service validates that the submitted
  public key is a well-formed key in a supported algorithm (RSA ≥2048 bits,
  ED25519, ECDSA P-256/P-384) and that the derived fingerprint does not already
  exist on the instance (prevents cross-account key reuse).
entry_points:
- EP-GL-SSH-KEY-API-CREATE

data_flow:
- mode: READ
  concept: C-GL-SSH-KEY
  attribute: key
  notes: Public key material parsed to extract type, size, and fingerprint.
- mode: READ
  concept: C-GL-SSH-KEY
  attribute: fingerprint
  notes: Derived fingerprint checked against all existing keys for uniqueness.

trust:
  user_input:
    - "key material from request body (attacker-controlled; parse carefully)"
    - "title from request body"
  validation_points:
    - "Key type must be in allowed list (RSA, ED25519, ECDSA)"
    - "RSA key bit length must be >= 2048"
    - "Fingerprint must not already be registered on the instance"
    - "No private key material accepted (public-only check)"

key_transformations:
  - type: STATE_CHANGE
    description: >
      Key format validated and fingerprint derived; result passed to
      storage step if validation passes.

pre_invariants:
- INV-GL-USER-AUTHENTICATED
post_invariants:
- INV-GL-SSH-KEY-FORMAT-VALID
related_interactions:
  - I-GL-SSH-KEY-ADD-001

error_responses:
- code: 400
  condition: Key is not a supported format or algorithm
  response_body: "Key is invalid"
- code: 400
  condition: RSA key is too short (< 2048 bits)
  response_body: "Key length must be at least 2048 bits"
- code: 422
  condition: Fingerprint already exists on the instance
  response_body: "Fingerprint has already been taken"

security_insights:
  red_flags:
    - "Parsing untrusted key material; use a library that limits parse depth and rejects malformed keys"
    - "Cross-account key reuse enables impersonation if SSH authentication relies solely on key presence"
  assumptions:
    - "DSA keys are rejected regardless of bit length (deprecated algorithm)"

status: ACTIVE
---
