---
id: F-GL-ADMIN-SPAM-LOG-VIEW
name: Admin Spam Log View with Safe Row Rendering
actor: C-GL-USER
goal: >
  Allow an administrator to view a paginated spam log, with each log entry
  rendered as a safe HTML row using context-aware encoding for all
  attacker-controlled fields.
trigger:
  type: user_action
  description: Admin navigates to the spam log admin panel page.
preconditions:
  - type: invariant
    invariant: INV-GL-USER-AUTHENTICATED
    description: Actor has a valid authenticated session.
  - type: invariant
    invariant: INV-GL-ADMIN-ACCESS-REQUIRED
    description: Actor holds the admin role.
steps:
  - order: 1
    actor: C-GL-USER
    interaction: I-GL-ADMIN-SPAM-LOG-QUERY-001
    purpose: >
      Enforce admin authorization and retrieve a bounded, paginated list of
      spam log entries from the data store.
    pre:
      - INV-GL-USER-AUTHENTICATED
      - INV-GL-ADMIN-ACCESS-REQUIRED
    post:
      - INV-GL-SPAM-LOG-ACCESS-AUTHORIZED
  - order: 2
    actor: C-GL-SPAM-LOG-ENTRY
    interaction: I-GL-ADMIN-SPAM-LOG-ROW-RENDER-001
    purpose: >
      Render each spam log entry as an HTML table row with context-aware
      encoding applied to all attacker-controlled fields before output.
    pre:
      - INV-GL-HTML-OUTPUT-CONTEXT-ENCODING-ENFORCED
    post:
      - INV-GL-HTML-OUTPUT-CONTEXT-ENCODING-ENFORCED
postconditions:
  - type: invariant
    invariant: INV-GL-HTML-OUTPUT-CONTEXT-ENCODING-ENFORCED
    description: All attacker-controlled fields in rendered rows are context-encoded.
  - type: invariant
    invariant: INV-GL-SPAM-LOG-ACCESS-AUTHORIZED
    description: Log data was only returned to an authenticated admin.
status: ACTIVE
---
