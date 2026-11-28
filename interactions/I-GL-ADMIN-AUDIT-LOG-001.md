---
id: I-GL-ADMIN-AUDIT-LOG-001
name: Write Admin Audit Log Entry
from_concept: C-GL-USER
to_concept: C-GL-AUDIT-LOG
action: CREATE
description: >
  An audit log record is appended for every security-relevant admin action
  (block/unblock, impersonation, settings change, role modification). Audit
  entries must be written atomically with the triggering action and must
  be protected from tampering or deletion by non-admin users.
entry_points:
- EP-GL-ADMIN-AUDIT-LOG-READ

data_flow:
- mode: READ
  concept: C-GL-USER
  attribute: user_id
  notes: Admin user who performed the action.
- mode: CREATE
  concept: C-GL-AUDIT-LOG
  attribute: event_record
  notes: Audit event written with event type, actor, target, details, and timestamp.

trust:
  user_input: []
  validation_points:
    - "Audit log entries are system-generated; content is not directly user-controlled"
    - "Audit log is append-only; no delete endpoint exposed"

key_transformations:
  - type: CREATE
    description: >
      Immutable audit event record created capturing the admin action for compliance
      and forensic purposes.

pre_invariants:
- INV-GL-ADMIN-ACCESS-REQUIRED
post_invariants:
- INV-GL-AUDIT-LOG-WRITTEN

error_responses:
- code: 500
  condition: Audit log storage unavailable
  response_body: "Internal error recording audit event"

status: ACTIVE
---
