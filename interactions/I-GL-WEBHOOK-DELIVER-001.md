---
id: I-GL-WEBHOOK-DELIVER-001
name: Deliver Webhook Event Payload
from_concept: C-GL-PROJECT
to_concept: C-GL-WEBHOOK
action: CREATE
description: >
  When a subscribed event occurs, GitLab constructs a JSON payload describing
  the event, computes an HMAC-SHA256 signature using the stored secret token,
  and sends an HTTP POST to the configured webhook URL. Failed deliveries are
  retried with exponential backoff; the URL must be re-validated for SSRF at
  delivery time.
entry_points:
- EP-GL-WEBHOOK-DELIVER

data_flow:
- mode: READ
  concept: C-GL-WEBHOOK
  attribute: url
  notes: Delivery target; SSRF check re-applied at delivery time (DNS rebinding defense).
- mode: READ
  concept: C-GL-WEBHOOK
  attribute: secret_token
  notes: Decrypted secret used to compute X-Gitlab-Token HMAC signature.
- mode: CREATE
  concept: C-GL-WEBHOOK
  attribute: delivery_record
  notes: Delivery attempt logged with request/response for debugging.

trust:
  user_input: []
  validation_points:
    - "Target URL re-resolved at delivery time; private IP targets rejected (DNS rebinding defense)"
    - "HMAC signature computed over full payload body"
    - "Connection timeout enforced to prevent hung deliveries"
    - "Response body from webhook endpoint is not executed or trusted"

key_transformations:
  - type: CREATE
    description: >
      Event payload signed and POSTed to webhook URL; delivery outcome logged
      with response status for debugging.

pre_invariants:
- INV-GL-WEBHOOK-CONFIGURED
post_invariants:
- INV-GL-WEBHOOK-DELIVERED

error_responses:
- code: 422
  condition: Webhook URL resolves to private address at delivery time (DNS rebinding)
  response_body: "URL is blocked"
- code: 503
  condition: Webhook endpoint returns non-2xx or times out
  response_body: "Delivery failed — will retry"

security_insights:
  red_flags:
    - "DNS rebinding: URL validated at creation but resolves to internal host at delivery — must re-check at delivery"
    - "Webhook response body must never be executed or trusted as a command"

status: ACTIVE
---
