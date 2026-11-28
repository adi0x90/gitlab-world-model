---
id: I-GL-WEBHOOK-CREATE-001
name: Create Project Webhook
from_concept: C-GL-USER
to_concept: C-GL-WEBHOOK
action: CREATE
description: >
  A project maintainer creates a webhook by providing a target URL, optional
  HMAC secret token, and event subscriptions. The URL is validated against
  an SSRF allowlist/denylist before storage. The secret token is stored
  encrypted and used to sign delivery payloads.
entry_points:
- EP-GL-WEBHOOK-API-CREATE

data_flow:
- mode: READ
  concept: C-GL-MEMBERSHIP
  attribute: access_level
  notes: Requester must have at least Maintainer access to create webhooks.
- mode: READ
  concept: C-GL-WEBHOOK
  attribute: url
  notes: "Target URL validated for SSRF before storage (blocked: localhost, link-local, metadata endpoints)."
- mode: CREATE
  concept: C-GL-WEBHOOK
  attribute: webhook_record
  notes: Webhook stored with URL, encrypted secret token, and subscribed events.

trust:
  user_input:
    - "url from request body (SSRF surface — must be validated)"
    - "secret_token from request body (treated as sensitive)"
    - "events list from request body"
    - "enable_ssl_verification from request body"
  validation_points:
    - "URL must not resolve to a private or loopback address (SSRF protection)"
    - "URL scheme must be HTTPS (or HTTP if explicitly allowed by instance config)"
    - "Secret token stored encrypted at rest"

key_transformations:
  - type: CREATE
    description: >
      Webhook record created with validated URL and encrypted secret; webhook
      immediately active for subscribed events.

pre_invariants:
- INV-GL-USER-AUTHENTICATED
- INV-GL-WEBHOOK-URL-SSRF-PROTECTED
post_invariants:
- INV-GL-WEBHOOK-CONFIGURED

error_responses:
- code: 400
  condition: URL resolves to a private IP address (SSRF blocked)
  response_body: "URL is blocked: Requests to the local network are not allowed"
- code: 403
  condition: Requester lacks Maintainer access
  response_body: "Access denied"
- code: 422
  condition: URL is missing or malformed
  response_body: "URL can't be blank"

security_insights:
  red_flags:
    - "SSRF: webhook URL must be DNS-resolved at validation AND at delivery (DNS rebinding attack)"
    - "Disabling SSL verification allows MITM on payload delivery"

status: ACTIVE
---
