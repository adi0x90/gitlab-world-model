---
id: C-GL-WORKSPACE-PROVISIONER
name: Workspace Provisioner
status: ACTIVE
version: 1.0.0
promise: >
  The provisioner persists and materializes workspace state using validated
  devfile output while enforcing confinement and least-privilege write scope.
attributes:
  - name: writable_paths
    type: array
    sensitive: true
  - name: workspace_root
    type: string
    sensitive: true
  - name: process_uid
    type: integer
    sensitive: false
entry_points:
  - EP-GL-INTERNAL-WORKSPACE-CREATE
invariants:
  - INV-GL-WORKSPACE-PROVISION-CONFINED-ROOT
  - INV-GL-WORKSPACE-PROVISION-LEAST-PRIVILEGE
---

