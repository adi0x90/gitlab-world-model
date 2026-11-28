---
id: I-GL-FLATTEN-DEVFILE-001
name: Flatten Devfile Into Processed Form
from_concept: C-GL-DEVFILE-PROCESSOR
to_concept: C-GL-DEVFILE
action: EXECUTE
entry_points:
  - EP-GL-INTERNAL-DEVFILE-FLATTEN
data_flow:
  - mode: READ
    concept: C-GL-DEVFILE
    attribute: raw_yaml
    notes: Input to flatten parser.
  - mode: CREATE
    concept: C-GL-DEVFILE
    attribute: processed_devfile
    notes: Parsed and flattened structure for post-checks.
key_transformations:
  - type: UPDATE
    description: >
      Nested devfile with parent references flattened into a normalized
      processed_devfile form; the flattening resolves and merges parent
      components, producing the canonical structure for post-flatten validation.
pre_invariants:
  - INV-GL-DEVFILE-FLATTEN-GATED-BY-PRECHECK
post_invariants:
  - INV-GL-DEVFILE-POST-FLATTEN-CONSTRAINTS-ENFORCED
error_responses:
  - code: 400
    condition: flatten parser raised CLI error
    response_body: WorkspaceCreateDevfileFlattenFailed
    related_invariant: INV-GL-DEVFILE-FLATTEN-GATED-BY-PRECHECK
status: ACTIVE
description: >
  Runs flattening only after prechecks, producing normalized devfile data for
  strict post-flatten validation.
---

