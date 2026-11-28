---
id: F-GL-ADMIN-SETTINGS-UPDATE
name: Application Settings Validation and Persistence
actor: C-GL-USER
goal: >
  Allow an administrator to update application-wide configuration settings,
  with value validation enforced before any change is persisted and all
  modifications recorded in the audit log.
trigger:
  type: user_action
  description: Administrator submits updated settings via API or admin web panel.
preconditions:
  - type: invariant
    invariant: INV-GL-USER-AUTHENTICATED
    description: Actor holds a valid authenticated admin session.
  - type: invariant
    invariant: INV-GL-ADMIN-ACCESS-REQUIRED
    description: Actor holds the admin role (verified server-side, not only via routing).
steps:
  - order: 1
    actor: C-GL-USER
    interaction: I-GL-ADMIN-SETTINGS-VALIDATE-001
    purpose: >
      Validate submitted setting keys and values: verify keys are known, values
      are correctly typed, and security-critical settings are not lowered below
      enforced minimums.
    pre:
      - INV-GL-USER-AUTHENTICATED
      - INV-GL-ADMIN-ACCESS-REQUIRED
    post:
      - INV-GL-SETTINGS-VALIDATED
  - order: 2
    actor: C-GL-USER
    interaction: I-GL-ADMIN-SETTINGS-UPDATE-001
    purpose: >
      Persist validated settings and invalidate the configuration cache so
      changes take effect immediately; write audit event with before/after values.
    pre:
      - INV-GL-USER-AUTHENTICATED
      - INV-GL-ADMIN-ACCESS-REQUIRED
      - INV-GL-SETTINGS-VALIDATED
    post:
      - INV-GL-SETTINGS-APPLIED
      - INV-GL-AUDIT-LOG-WRITTEN
postconditions:
  - type: invariant
    invariant: INV-GL-SETTINGS-APPLIED
    description: Validated settings applied instance-wide; configuration cache cleared.
  - type: invariant
    invariant: INV-GL-AUDIT-LOG-WRITTEN
    description: Settings change recorded in audit log with actor identity and changed values.
status: ACTIVE
---
