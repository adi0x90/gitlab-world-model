---
id: I-GL-DEVFILE-TO-WORKSPACE-MANIFEST-001
name: Materialize Workspace Manifest From Devfile
from_concept: C-GL-DEVFILE
to_concept: C-GL-WORKSPACE
action: CREATE
entry_points:
  - EP-GL-INTERNAL-WORKSPACE-CREATE
data_flow:
  - mode: READ
    concept: C-GL-DEVFILE
    attribute: processed_devfile
    notes: Consume validated and flattened devfile output.
  - mode: READ
    concept: C-GL-DEVFILE
    attribute: mount_paths
    notes: Convert mount directives into workspace pod spec.
  - mode: CREATE
    concept: C-GL-WORKSPACE
    attribute: desired_state
    notes: Provision target state from confined manifest.
key_transformations:
  - type: CREATE
    description: >
      Validated devfile mount directives converted into a workspace desired_state
      manifest; mount paths that escape the confined root are rejected before
      the manifest is passed to the provisioner.
pre_invariants:
  - INV-GL-DEVFILE-MOUNT-PATH-CONFINED
  - INV-GL-DEVFILE-POST-FLATTEN-CONSTRAINTS-ENFORCED
post_invariants:
  - INV-GL-WORKSPACE-PROVISION-CONFINED-ROOT
  - INV-GL-WORKSPACE-CONFIG-BOUNDARY-ENFORCED
error_responses:
  - code: 422
    condition: Derived manifest includes host-level or out-of-root mount path
    response_body: Devfile mount path rejected
    related_invariant: INV-GL-DEVFILE-MOUNT-PATH-CONFINED
status: ACTIVE
description: >
  Converts processed devfile configuration into a workspace provisioning manifest
  while enforcing mount-path confinement.
---
