---
id: F-GL-WEBHOOK-CREATE
name: Webhook Configuration with URL Validation and Test Delivery
actor: C-GL-USER
goal: >
  Allow a project maintainer to configure a webhook by providing a target URL
  and optional HMAC secret, with the URL validated for SSRF safety before
  storage and a test delivery confirming connectivity.
trigger:
  type: user_action
  description: Project maintainer submits the webhook configuration form or API endpoint.
preconditions:
  - type: invariant
    invariant: INV-GL-USER-AUTHENTICATED
    description: Actor holds a valid authenticated session with Maintainer+ access.
steps:
  - order: 1
    actor: C-GL-USER
    interaction: I-GL-WEBHOOK-CREATE-001
    purpose: >
      Validate the webhook URL against the SSRF allowlist/denylist; store the
      configuration with encrypted secret token and subscribed events.
    pre:
      - INV-GL-USER-AUTHENTICATED
      - INV-GL-WEBHOOK-URL-SSRF-PROTECTED
    post:
      - INV-GL-WEBHOOK-CONFIGURED
  - order: 2
    actor: C-GL-PROJECT
    interaction: I-GL-WEBHOOK-DELIVER-001
    purpose: >
      Send a test ping delivery to the configured URL to confirm connectivity;
      re-apply SSRF check at delivery time to defend against DNS rebinding.
    pre:
      - INV-GL-WEBHOOK-CONFIGURED
    post:
      - INV-GL-WEBHOOK-DELIVERED
postconditions:
  - type: invariant
    invariant: INV-GL-WEBHOOK-CONFIGURED
    description: Webhook active for subscribed events.
  - type: custom
    description: SSRF protection applied at both configuration time and delivery time.
status: ACTIVE
---
