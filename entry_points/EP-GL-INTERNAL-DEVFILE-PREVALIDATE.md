---
id: EP-GL-INTERNAL-DEVFILE-PREVALIDATE
title: Internal Devfile Pre-Flatten Validation
owner_concept: C-GL-DEVFILE-PROCESSOR
method: Event
path: RemoteDevelopment::Workspaces::Create::PreFlattenDevfileValidator.validate
action: ACCESS
auth_required: false
parameters:
  - name: devfile
    type: object
    required: true
governed_by_invariants:
  - INV-GL-DEVFILE-SCHEMA-VERSION-ENFORCED
  - INV-GL-DEVFILE-PARENT-INHERITANCE-BLOCKED
status: ACTIVE
---

