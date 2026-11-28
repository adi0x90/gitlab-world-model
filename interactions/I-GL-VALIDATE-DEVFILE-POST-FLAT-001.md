---
id: I-GL-VALIDATE-DEVFILE-POST-FLAT-001
name: Validate Flattened Devfile Constraints
from_concept: C-GL-DEVFILE-PROCESSOR
to_concept: C-GL-DEVFILE
action: ACCESS
entry_points:
  - EP-GL-INTERNAL-DEVFILE-POSTVALIDATE
data_flow:
  - mode: READ
    concept: C-GL-DEVFILE
    attribute: processed_devfile
    notes: Validate components, commands, events, and variables.
pre_invariants:
  - INV-GL-DEVFILE-POST-FLATTEN-CONSTRAINTS-ENFORCED
post_invariants:
  - INV-GL-DEVFILE-RESERVED-PREFIX-BLOCKED
error_responses:
  - code: 400
    condition: processed devfile has no components or unsupported section
    response_body: Post flatten validation failed
    related_invariant: INV-GL-DEVFILE-POST-FLATTEN-CONSTRAINTS-ENFORCED
  - code: 400
    condition: processed devfile uses reserved gl- prefix
    response_body: Reserved prefix not allowed
    related_invariant: INV-GL-DEVFILE-RESERVED-PREFIX-BLOCKED
status: ACTIVE
description: >
  Ensures flattened content is safe and policy-compliant before workspace persistence.
---

