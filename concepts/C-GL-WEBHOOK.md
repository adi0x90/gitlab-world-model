---
id: C-GL-WEBHOOK
name: Webhook
status: ACTIVE
version: 1.0.0
archetype: Integration/Outbound
promise: >
  A configured endpoint that GitLab calls when project events occur. The
  webhook URL is attacker-controlled at configuration time; SSRF protection
  must prevent delivery to internal network addresses. The secret token is
  used to sign payloads via HMAC; its confidentiality is required for
  authenticity guarantees.
attributes:
- name: webhook_id
  type: string
  description: Unique webhook identifier
  sensitive: false
- name: url
  type: string
  description: Target URL for event delivery (attacker-controlled, SSRF surface)
  sensitive: false
- name: secret_token
  type: string
  description: HMAC signing secret (confidential)
  sensitive: true
- name: project_id
  type: reference
  description: Project that owns the webhook
  sensitive: false
- name: events
  type: array
  description: Event types that trigger delivery (push, merge_request, etc.)
  sensitive: false
- name: enable_ssl_verification
  type: boolean
  description: Whether TLS certificate of target URL is verified
  sensitive: false
invariants:
- INV-GL-USER-AUTHENTICATED
- INV-GL-WEBHOOK-URL-SSRF-PROTECTED
entry_points:
- EP-GL-WEBHOOK-API-CREATE
- EP-GL-WEBHOOK-API-READ
- EP-GL-WEBHOOK-DELIVER
---
