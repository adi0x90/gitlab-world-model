---
id: EP-GL-INTERNAL-WORKSPACE-CREATE
title: Internal Workspace Creation Transaction
owner_concept: C-GL-WORKSPACE
method: Event
path: RemoteDevelopment::Workspaces::Create::Creator.create
action: CREATE
auth_required: false
parameters:
  - name: processed_devfile
    type: object
    required: true
  - name: workspace_name
    type: string
    required: true
  - name: workspace_namespace
    type: string
    required: true
governed_by_invariants:
  - INV-GL-WORKSPACE-PROVISION-CONFINED-ROOT
  - INV-GL-WORKSPACE-PROVISION-LEAST-PRIVILEGE
  - INV-GL-WORKSPACE-CONFIG-BOUNDARY-ENFORCED
status: ACTIVE
---
