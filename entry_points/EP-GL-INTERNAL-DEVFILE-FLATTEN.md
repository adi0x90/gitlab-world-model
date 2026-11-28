---
id: EP-GL-INTERNAL-DEVFILE-FLATTEN
title: Internal Devfile Flatten
owner_concept: C-GL-DEVFILE-PROCESSOR
method: Event
path: RemoteDevelopment::Workspaces::Create::DevfileFlattener.flatten
action: EXECUTE
auth_required: false
parameters:
  - name: devfile_yaml
    type: string
    required: true
attacker_controlled_inputs:
  - devfile_yaml
governed_by_invariants:
  - INV-GL-DEVFILE-FLATTEN-GATED-BY-PRECHECK
  - INV-GL-DEVFILE-POST-FLATTEN-CONSTRAINTS-ENFORCED
status: ACTIVE
---

