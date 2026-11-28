---
id: C-GL-DEVFILE-PARENT
name: Devfile Parent Reference
status: ACTIVE
version: 1.0.0
promise: >
  A parent reference in a devfile is an untrusted inheritance input that must be
  source-restricted and authorization-bound before any flatten or merge step.
attributes:
  - name: parent_uri
    type: string
    sensitive: false
  - name: parent_source_type
    type: enum
    enum_values: [none, project_blob, registry_url, local_file]
    sensitive: false
  - name: parent_ref
    type: string
    sensitive: false
entry_points:
  - EP-GL-INTERNAL-DEVFILE-PREVALIDATE
  - EP-GL-INTERNAL-DEVFILE-FLATTEN
invariants:
  - INV-GL-DEVFILE-PARENT-INHERITANCE-BLOCKED
  - INV-GL-DEVFILE-PARENT-SOURCE-ALLOWLIST
---

