---
id: I-GL-VALIDATE-DEVFILE-PRE-FLAT-001
name: Validate Devfile Before Flattening
from_concept: C-GL-DEVFILE
to_concept: C-GL-DEVFILE-PROCESSOR
action: ACCESS
entry_points:
  - EP-GL-INTERNAL-DEVFILE-PREVALIDATE
data_flow:
  - mode: READ
    concept: C-GL-DEVFILE
    attribute: schema_version
    notes: Enforce exact supported schema.
  - mode: READ
    concept: C-GL-DEVFILE
    attribute: parent
    notes: Reject explicit parent inheritance.
pre_invariants:
  - INV-GL-DEVFILE-SOURCE-BOUND-TO-REPO-REF
post_invariants:
  - INV-GL-DEVFILE-SCHEMA-VERSION-ENFORCED
  - INV-GL-DEVFILE-PARENT-INHERITANCE-BLOCKED
error_responses:
  - code: 400
    condition: schemaVersion not supported or invalid
    response_body: schemaVersion is not supported
    related_invariant: INV-GL-DEVFILE-SCHEMA-VERSION-ENFORCED
  - code: 400
    condition: parent inheritance present
    response_body: Inheriting from parent is not yet supported
    related_invariant: INV-GL-DEVFILE-PARENT-INHERITANCE-BLOCKED
status: ACTIVE
description: >
  Applies pre-flatten guardrails that block unsupported schema versions and parent inheritance.
---

