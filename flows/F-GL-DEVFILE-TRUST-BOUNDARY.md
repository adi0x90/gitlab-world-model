---
id: F-GL-DEVFILE-TRUST-BOUNDARY
name: Devfile Trust Boundary Enforcement
actor: C-GL-DEVFILE-PROCESSOR
goal: Ensure untrusted devfile input cannot cross into provisioning without gates.
trigger:
  type: system_event
  description: Workspace create chain reaches devfile processing stage.
preconditions:
  - type: invariant
    invariant: INV-GL-DEVFILE-SOURCE-BOUND-TO-REPO-REF
  - type: invariant
    invariant: INV-GL-DEVFILE-PARENT-INHERITANCE-BLOCKED
steps:
  - order: 1
    actor: C-GL-PROJECT
    interaction: I-GL-FETCH-DEVFILE-001
    purpose: Bind input to repository source-of-truth.
  - order: 2
    actor: C-GL-DEVFILE-PROCESSOR
    interaction: I-GL-VALIDATE-DEVFILE-PRE-FLAT-001
    purpose: Reject dangerous pre-flatten structures.
  - order: 3
    actor: C-GL-DEVFILE-PROCESSOR
    interaction: I-GL-FLATTEN-DEVFILE-001
    purpose: Normalize input under precheck gate.
  - order: 4
    actor: C-GL-DEVFILE-PROCESSOR
    interaction: I-GL-VALIDATE-DEVFILE-POST-FLAT-001
    purpose: Confirm flattened output is policy-compliant.
postconditions:
  - type: invariant
    invariant: INV-GL-DEVFILE-POST-FLATTEN-CONSTRAINTS-ENFORCED
  - type: invariant
    invariant: INV-GL-DEVFILE-RESERVED-PREFIX-BLOCKED
status: ACTIVE
---

