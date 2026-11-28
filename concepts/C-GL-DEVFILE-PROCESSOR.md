---
id: C-GL-DEVFILE-PROCESSOR
name: Devfile Processing Chain
status: ACTIVE
version: 1.0.0
promise: >
  The processor executes validation and flattening in a strict sequence so
  untrusted devfile input cannot cross into provisioning without controls.
attributes:
  - name: stage
    type: enum
    enum_values: [fetch, pre_validate, flatten, post_validate]
    sensitive: false
  - name: parser_backend
    type: string
    sensitive: false
entry_points:
  - EP-GL-INTERNAL-DEVFILE-PREVALIDATE
  - EP-GL-INTERNAL-DEVFILE-FLATTEN
  - EP-GL-INTERNAL-DEVFILE-POSTVALIDATE
invariants:
  - INV-GL-DEVFILE-FLATTEN-GATED-BY-PRECHECK
  - INV-GL-DEVFILE-POST-FLATTEN-CONSTRAINTS-ENFORCED
  - INV-GL-DEVFILE-RESERVED-PREFIX-BLOCKED
---

