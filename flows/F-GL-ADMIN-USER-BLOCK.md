---
id: F-GL-ADMIN-USER-BLOCK
name: Admin User Account Block with Audit Logging
actor: C-GL-USER
goal: >
  Allow an administrator to block or unblock a user account, with admin role
  verified in the service layer and every state change recorded in the
  immutable audit log.
trigger:
  type: user_action
  description: Administrator submits a block or unblock action via API or admin web panel.
preconditions:
  - type: invariant
    invariant: INV-GL-USER-AUTHENTICATED
    description: Actor holds a valid authenticated admin session.
  - type: invariant
    invariant: INV-GL-ADMIN-ACCESS-REQUIRED
    description: Actor holds the admin role (verified server-side).
steps:
  - order: 1
    actor: C-GL-USER
    interaction: I-GL-ADMIN-USER-BLOCK-001
    purpose: >
      Verify the requester holds the admin role; apply the block/unblock state
      change; invalidate all active sessions for the blocked user immediately.
    pre:
      - INV-GL-USER-AUTHENTICATED
      - INV-GL-ADMIN-ACCESS-REQUIRED
    post:
      - INV-GL-USER-BLOCKED
  - order: 2
    actor: C-GL-USER
    interaction: I-GL-ADMIN-AUDIT-LOG-001
    purpose: >
      Write an immutable audit event capturing the admin identity, target user,
      action taken, and timestamp for compliance and forensic purposes.
    pre:
      - INV-GL-ADMIN-ACCESS-REQUIRED
    post:
      - INV-GL-AUDIT-LOG-WRITTEN
postconditions:
  - type: invariant
    invariant: INV-GL-USER-BLOCKED
    description: Target user account state updated; active sessions terminated if blocked.
  - type: invariant
    invariant: INV-GL-AUDIT-LOG-WRITTEN
    description: Admin action recorded in the immutable audit log.
status: ACTIVE
---
