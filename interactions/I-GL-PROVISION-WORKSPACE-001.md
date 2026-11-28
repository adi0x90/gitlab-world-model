---
id: I-GL-PROVISION-WORKSPACE-001
name: Persist Workspace And Provisioning Metadata
from_concept: C-GL-WORKSPACE-PROVISIONER
to_concept: C-GL-WORKSPACE
action: CREATE
entry_points:
  - EP-GL-INTERNAL-WORKSPACE-CREATE
data_flow:
  - mode: CREATE
    concept: C-GL-WORKSPACE
    attribute: workspace_id
    notes: Create workspace record transactionally.
  - mode: WRITE
    concept: C-GL-WORKSPACE-PROVISIONER
    attribute: writable_paths
    notes: Apply bounded writable paths for runtime.
key_transformations:
  - type: CREATE
    description: >
      Workspace record created transactionally and provisioner assigned bounded
      writable_paths; the writable path set is derived from the devfile manifest
      and must stay within the confined root.
pre_invariants:
  - INV-GL-WORKSPACE-PROVISION-CONFINED-ROOT
  - INV-GL-WORKSPACE-PROVISION-LEAST-PRIVILEGE
post_invariants:
  - INV-GL-WORKSPACE-CONFIG-BOUNDARY-ENFORCED
error_responses:
  - code: 400
    condition: model creation failed inside transaction
    response_body: WorkspaceCreateFailed
    related_invariant: INV-GL-WORKSPACE-PROVISION-CONFINED-ROOT
status: ACTIVE
description: >
  Performs transactional workspace creation after devfile chain completion while
  enforcing provisioning confinement assumptions.
---
