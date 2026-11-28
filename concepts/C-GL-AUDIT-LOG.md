---
id: C-GL-AUDIT-LOG
name: Audit Log Entry
status: ACTIVE
version: 1.0.0
archetype: Data/Immutable
promise: >
  An append-only record of security-relevant admin and user actions (account
  blocks, role changes, settings updates, impersonation events). Audit log
  entries must be written regardless of whether the triggering action succeeds
  or fails, and must be protected from tampering by non-admin users.
attributes:
- name: event_id
  type: string
  description: Unique audit event identifier
  sensitive: false
- name: event_type
  type: string
  description: Type of action recorded (e.g., user_blocked, settings_changed)
  sensitive: false
- name: author_id
  type: reference
  description: Admin who performed the action
  sensitive: false
- name: target_id
  type: reference
  description: Entity affected by the action (user, project, setting)
  sensitive: false
- name: details
  type: string
  description: Additional context about the change
  sensitive: false
- name: created_at
  type: timestamp
  description: When the event was recorded
  sensitive: false
- name: ip_address
  type: string
  description: IP address of the admin who performed the action
  sensitive: false
invariants:
- INV-GL-ADMIN-ACCESS-REQUIRED
entry_points:
- EP-GL-ADMIN-AUDIT-LOG-READ
---
