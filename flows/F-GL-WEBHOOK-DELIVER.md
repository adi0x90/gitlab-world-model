---
id: F-GL-WEBHOOK-DELIVER
name: Webhook Event Payload Signing and Delivery
actor: C-GL-PROJECT
goal: >
  Deliver a signed event payload to a configured webhook URL when a subscribed
  project event occurs, with HMAC signature computed before delivery and SSRF
  protection re-applied at delivery time.
trigger:
  type: system_event
  description: >
    A subscribed project event occurs (push, merge request state change, issue
    created, etc.) triggering the webhook delivery pipeline.
preconditions:
  - type: invariant
    invariant: INV-GL-WEBHOOK-CONFIGURED
    description: A webhook with a matching event subscription exists for the project.
steps:
  - order: 1
    actor: C-GL-PROJECT
    interaction: I-GL-WEBHOOK-SIGN-001
    purpose: >
      Construct the JSON event payload, compute HMAC-SHA256 signature using the
      stored secret token, and prepare the delivery with X-Gitlab-Token header.
    pre:
      - INV-GL-WEBHOOK-CONFIGURED
    post:
      - INV-GL-WEBHOOK-PAYLOAD-SIGNED
  - order: 2
    actor: C-GL-PROJECT
    interaction: I-GL-WEBHOOK-DELIVER-001
    purpose: >
      POST the signed payload to the webhook URL; re-resolve DNS to defend against
      DNS rebinding; log the delivery outcome for debugging.
    pre:
      - INV-GL-WEBHOOK-PAYLOAD-SIGNED
      - INV-GL-WEBHOOK-URL-SSRF-PROTECTED
    post:
      - INV-GL-WEBHOOK-DELIVERED
postconditions:
  - type: invariant
    invariant: INV-GL-WEBHOOK-DELIVERED
    description: Signed event payload delivered to the webhook URL; delivery logged.
  - type: custom
    description: DNS rebinding defense applied at delivery time in addition to configuration time.
status: ACTIVE
---
