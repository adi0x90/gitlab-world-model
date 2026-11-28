---
id: EP-GL-INTERNAL-DEVFILE-FETCH
title: Internal Devfile Fetch
owner_concept: C-GL-DEVFILE
method: Event
path: RemoteDevelopment::Workspaces::Create::DevfileFetcher.fetch
action: READ
auth_required: false
parameters:
  - name: project
    type: object
    required: true
  - name: devfile_ref
    type: string
    required: true
  - name: devfile_path
    type: string
    required: true
attacker_controlled_inputs:
  - devfile_ref
  - devfile_path
governed_by_invariants:
  - INV-GL-DEVFILE-SOURCE-BOUND-TO-REPO-REF
status: ACTIVE
---

