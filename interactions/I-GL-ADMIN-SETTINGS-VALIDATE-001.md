---
id: I-GL-ADMIN-SETTINGS-VALIDATE-001
name: Validate Application Setting Values
from_concept: C-GL-USER
to_concept: C-GL-CONFIG
action: READ
description: >
  Before persisting application settings, the service validates that each
  submitted setting value is of the correct type, within allowed ranges, and
  coherent with dependent settings. Validation prevents disabling security-
  critical controls (e.g., setting minimum password length below threshold).
entry_points:
- EP-GL-ADMIN-SETTINGS-API-UPDATE
- EP-GL-ADMIN-SETTINGS-WEB-UPDATE

data_flow:
- mode: READ
  concept: C-GL-USER
  attribute: admin_role
  notes: Admin role must be confirmed before accepting any setting values.
- mode: READ
  concept: C-GL-CONFIG
  attribute: setting_key
  notes: Submitted keys validated against the list of known, modifiable settings.

trust:
  user_input:
    - "setting key-value pairs from request body (attacker-controlled)"
  validation_points:
    - "Unknown setting keys rejected"
    - "Value types validated (integer, boolean, string format)"
    - "Security-critical settings (min password length, rate limits) have enforced minimums"

key_transformations:
  - type: STATE_CHANGE
    description: >
      Setting values validated; validated values passed forward to the settings
      persistence step.

pre_invariants:
- INV-GL-USER-AUTHENTICATED
- INV-GL-ADMIN-ACCESS-REQUIRED
post_invariants:
- INV-GL-SETTINGS-VALIDATED
related_interactions:
  - I-GL-ADMIN-SETTINGS-UPDATE-001

error_responses:
- code: 400
  condition: Unknown setting key submitted
  response_body: "Unknown setting"
- code: 400
  condition: Value out of allowed range or wrong type
  response_body: "Value is invalid"
- code: 403
  condition: Requester does not hold admin role
  response_body: "Access denied"

status: ACTIVE
---
