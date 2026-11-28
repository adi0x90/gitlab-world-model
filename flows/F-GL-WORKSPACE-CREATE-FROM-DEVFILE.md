---
id: F-GL-WORKSPACE-CREATE-FROM-DEVFILE
name: Workspace Create From Devfile With Parent Controls
actor: C-GL-USER
goal: Create workspace from `.devfile.yaml` without parent-source or mount-path escape.
trigger:
  type: user_action
  description: User starts workspace creation referencing a devfile.
preconditions:
  - type: invariant
    invariant: INV-GL-WORKSPACE-CREATE-AUTHORIZED
  - type: invariant
    invariant: INV-GL-DEVFILE-FETCH-AUTH-CONTEXT-BOUND
  - type: invariant
    invariant: INV-GL-DEVFILE-PARENT-SOURCE-ALLOWLIST
steps:
  - order: 1
    actor: C-GL-PROJECT
    interaction: I-GL-FETCH-DEVFILE-001
    purpose: Bind devfile to project repo/ref with caller auth context.
    post:
      - INV-GL-DEVFILE-SOURCE-BOUND-TO-REPO-REF
      - INV-GL-DEVFILE-FETCH-AUTH-CONTEXT-BOUND
  - order: 2
    actor: C-GL-DEVFILE-PROCESSOR
    interaction: I-GL-RESOLVE-DEVFILE-PARENT-001
    purpose: Resolve and constrain parent inheritance source.
    post:
      - INV-GL-DEVFILE-PARENT-SOURCE-ALLOWLIST
  - order: 3
    actor: C-GL-DEVFILE-PROCESSOR
    interaction: I-GL-DEVFILE-TO-WORKSPACE-MANIFEST-001
    purpose: Materialize workspace manifest with mount-path confinement.
    post:
      - INV-GL-DEVFILE-MOUNT-PATH-CONFINED
      - INV-GL-WORKSPACE-PROVISION-CONFINED-ROOT
postconditions:
  - type: invariant
    invariant: INV-GL-WORKSPACE-CONFIG-BOUNDARY-ENFORCED
    description: Devfile-driven workspace create remains confined and policy-safe.
status: ACTIVE
---
