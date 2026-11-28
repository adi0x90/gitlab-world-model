---
id: I-GL-RESOLVE-DEVFILE-PARENT-001
name: Resolve Devfile Parent Reference
from_concept: C-GL-DEVFILE
to_concept: C-GL-DEVFILE-PARENT
action: READ
entry_points:
  - EP-GL-INTERNAL-DEVFILE-FLATTEN
data_flow:
  - mode: READ
    concept: C-GL-DEVFILE
    attribute: parent_uri
    notes: Read declared parent pointer before flatten/merge.
  - mode: CREATE
    concept: C-GL-DEVFILE-PARENT
    attribute: parent_source_type
    notes: Classify parent source for allowlist policy evaluation.
key_transformations:
  - type: CREATE
    description: >
      Devfile parent_uri classified into a parent_source_type for allowlist
      policy evaluation; the classification determines whether flattening is
      permitted to proceed to the parent source.
pre_invariants:
  - INV-GL-DEVFILE-PARENT-SOURCE-ALLOWLIST
  - INV-GL-DEVFILE-FETCH-AUTH-CONTEXT-BOUND
post_invariants:
  - INV-GL-DEVFILE-PARENT-SOURCE-ALLOWLIST
error_responses:
  - code: 422
    condition: Parent source not allowlisted for workspace creation
    response_body: Devfile parent source is not allowed
    related_invariant: INV-GL-DEVFILE-PARENT-SOURCE-ALLOWLIST
status: ACTIVE
description: >
  Resolves devfile parent references under strict source and identity
  constraints before flattening.
---

