---
id: EP-GL-INTERNAL-DEVFILE-POSTVALIDATE
title: Internal Devfile Post-Flatten Validation
owner_concept: C-GL-DEVFILE-PROCESSOR
method: Event
path: RemoteDevelopment::Workspaces::Create::PostFlattenDevfileValidator.validate
action: ACCESS
auth_required: false
parameters:
  - name: processed_devfile
    type: object
    required: true
governed_by_invariants:
  - INV-GL-DEVFILE-POST-FLATTEN-CONSTRAINTS-ENFORCED
  - INV-GL-DEVFILE-RESERVED-PREFIX-BLOCKED
status: ACTIVE
---

