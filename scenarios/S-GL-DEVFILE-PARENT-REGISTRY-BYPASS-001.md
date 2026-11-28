---
id: S-GL-DEVFILE-PARENT-REGISTRY-BYPASS-001
title: Devfile Parent Registry Bypass During Workspace Create
hypothesis: INV-GL-WORKSPACE-CONFIG-BOUNDARY-ENFORCED
targeted_invariants:
  - INV-GL-DEVFILE-PARENT-INHERITANCE-BLOCKED
  - INV-GL-DEVFILE-FLATTEN-GATED-BY-PRECHECK
  - INV-GL-WORKSPACE-CONFIG-BOUNDARY-ENFORCED
targeted_concepts:
  - C-GL-DEVFILE
  - C-GL-DEVFILE-PROCESSOR
  - C-GL-WORKSPACE
targeted_interactions:
  - I-GL-VALIDATE-DEVFILE-PRE-FLAT-001
  - I-GL-FLATTEN-DEVFILE-001
  - I-GL-PROVISION-WORKSPACE-001
attack_vector:
  anchor:
    type: entry_point
    ref: EP-GL-GQL-WORKSPACE-CREATE
    description: GraphQL workspace creation mutation.
  manipulation:
    type: mutate_param
    details: >
      Point devfile_ref and devfile_path at a malicious .devfile.yaml that
      embeds parent/registry inheritance semantics.
  parameter_bindings:
    - name: devfile_ref
      value: attacker-controlled-branch
    - name: devfile_path
      value: .devfile.yaml
  negative_sequence:
    description: Pre-flatten parent guard is bypassed and flatten runs on unsafe semantics.
    expected_rejection:
      - invariant: INV-GL-DEVFILE-PARENT-INHERITANCE-BLOCKED
        at: I-GL-VALIDATE-DEVFILE-PRE-FLAT-001
        error_code: 400
expected_outcome:
  if_vulnerable: >
    Workspace creation succeeds or advances using devfile content that should
    have been rejected by parent inheritance controls.
  if_secure: >
    Request is rejected before flatten or provisioning with validation failure.
status: DRAFT
---
