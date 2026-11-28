---
id: I-GL-SSH-KEY-ADD-001
name: Store Validated SSH Public Key
from_concept: C-GL-USER
to_concept: C-GL-SSH-KEY
action: CREATE
description: >
  After format validation, the SSH public key record is persisted against the
  authenticated user's account. The key is immediately usable for Git-over-SSH
  authentication.
entry_points:
- EP-GL-SSH-KEY-API-CREATE

data_flow:
- mode: READ
  concept: C-GL-USER
  attribute: user_id
  notes: Key is stored under the authenticated user's account.
- mode: CREATE
  concept: C-GL-SSH-KEY
  attribute: key_record
  notes: Key stored with title, fingerprint, and optional expiry.

trust:
  user_input:
    - "expires_at (optional; must be future date)"
  validation_points:
    - "Key format already validated in the dedicated validation step"
    - "Expiry must be in the future if provided"

key_transformations:
  - type: CREATE
    description: >
      SSH public key record created and associated with user account;
      key is active for Git-over-SSH authentication immediately.

pre_invariants:
- INV-GL-USER-AUTHENTICATED
- INV-GL-SSH-KEY-FORMAT-VALID
post_invariants:
- INV-GL-SSH-KEY-STORED
related_interactions:
  - I-GL-SSH-KEY-VALIDATE-001

error_responses:
- code: 422
  condition: Expiry date is in the past
  response_body: "Expires at must be a future date"
- code: 401
  condition: Session is not authenticated
  response_body: "Authentication required"

status: ACTIVE
---
