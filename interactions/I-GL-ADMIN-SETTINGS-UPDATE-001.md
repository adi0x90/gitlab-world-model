---
id: I-GL-ADMIN-SETTINGS-UPDATE-001
name: Persist Application Settings
from_concept: C-GL-USER
to_concept: C-GL-CONFIG
action: UPDATE
description: >
  After validation, application settings are persisted and the application
  configuration cache is invalidated so the new values take effect immediately.
  Changes are recorded in the audit log for compliance.
entry_points:
- EP-GL-ADMIN-SETTINGS-API-UPDATE
- EP-GL-ADMIN-SETTINGS-WEB-UPDATE

data_flow:
- mode: WRITE
  concept: C-GL-CONFIG
  attribute: setting_value
  notes: Validated setting values written to the application settings store.
- mode: CREATE
  concept: C-GL-AUDIT-LOG
  attribute: event_record
  notes: Settings change recorded in audit log with before/after values.

trust:
  user_input:
    - "validated setting values from prior settings-validation step"
  validation_points:
    - "Settings already validated before this step; this step performs the write"
    - "Audit log entry written atomically with the settings change"

key_transformations:
  - type: UPDATE
    description: >
      Application settings updated; configuration cache invalidated; audit event
      written capturing what changed and who changed it.

pre_invariants:
- INV-GL-USER-AUTHENTICATED
- INV-GL-ADMIN-ACCESS-REQUIRED
- INV-GL-SETTINGS-VALIDATED
post_invariants:
- INV-GL-SETTINGS-APPLIED
related_interactions:
  - I-GL-ADMIN-SETTINGS-VALIDATE-001
  - I-GL-ADMIN-AUDIT-LOG-001

error_responses:
- code: 500
  condition: Database write fails
  response_body: "Failed to save settings"
- code: 403
  condition: Requester does not hold admin role
  response_body: "Access denied"

status: ACTIVE
---
