---
id: I-GL-WEBHOOK-SIGN-001
name: Compute HMAC Signature for Webhook Payload
from_concept: C-GL-PROJECT
to_concept: C-GL-WEBHOOK
action: READ
description: >
  Before delivering a webhook event, GitLab constructs the JSON event payload
  and computes an HMAC-SHA256 signature over the payload body using the
  webhook's stored secret token. The signature is included in the
  X-Gitlab-Token header so the receiving system can verify authenticity.
entry_points:
- EP-GL-WEBHOOK-DELIVER

data_flow:
- mode: READ
  concept: C-GL-WEBHOOK
  attribute: secret_token
  notes: Stored secret decrypted for HMAC computation; never included in payload.
- mode: READ
  concept: C-GL-WEBHOOK
  attribute: url
  notes: Target URL read to include in delivery log and for re-SSRF check.

trust:
  user_input: []
  validation_points:
    - "Secret token decrypted from encrypted storage; never logged"
    - "HMAC computed over the complete payload body, not headers"

key_transformations:
  - type: STATE_CHANGE
    description: >
      HMAC-SHA256 signature computed; payload ready for delivery with
      X-Gitlab-Token header set.

pre_invariants:
- INV-GL-WEBHOOK-CONFIGURED
post_invariants:
- INV-GL-WEBHOOK-PAYLOAD-SIGNED

error_responses:
- code: 500
  condition: Secret token cannot be decrypted
  response_body: "Internal error computing webhook signature"

status: ACTIVE
---
