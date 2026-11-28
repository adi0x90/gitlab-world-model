---
id: S-GL-DEVFILE-FLATTEN-UNTRUSTED-CONTENT-002
title: Flattened Devfile Contains Unsupported Or Reserved Structures
hypothesis: INV-GL-DEVFILE-POST-FLATTEN-CONSTRAINTS-ENFORCED
targeted_invariants:
  - INV-GL-DEVFILE-POST-FLATTEN-CONSTRAINTS-ENFORCED
  - INV-GL-DEVFILE-RESERVED-PREFIX-BLOCKED
targeted_concepts:
  - C-GL-DEVFILE
  - C-GL-DEVFILE-PROCESSOR
attack_vector:
  anchor:
    type: interaction
    ref: I-GL-FLATTEN-DEVFILE-001
    description: Internal flatten stage output.
  manipulation:
    type: inject
    details: >
      Craft flattened devfile content with unsupported projects/events or gl-
      prefixed names in components, commands, events, or variables.
  negative_sequence:
    description: Post-flatten validator fails to reject forbidden structures.
    expected_rejection:
      - invariant: INV-GL-DEVFILE-POST-FLATTEN-CONSTRAINTS-ENFORCED
        at: I-GL-VALIDATE-DEVFILE-POST-FLAT-001
        error_code: 400
      - invariant: INV-GL-DEVFILE-RESERVED-PREFIX-BLOCKED
        at: I-GL-VALIDATE-DEVFILE-POST-FLAT-001
        error_code: 400
expected_outcome:
  if_vulnerable: >
    Workspace provisioning proceeds with flattened content that should fail
    structural policy checks.
  if_secure: >
    Post-flatten validation returns 400 and provisioning does not execute.
status: DRAFT
---
