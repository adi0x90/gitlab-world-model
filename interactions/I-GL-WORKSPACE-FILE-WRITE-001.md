---
id: I-GL-WORKSPACE-FILE-WRITE-001
name: User Writes File to Workspace
from_concept: C-GL-USER
to_concept: C-GL-FILE
action: CREATE
description: >
  An authenticated user creates or writes a file within their workspace boundaries.
  The file path must be validated and canonicalized to ensure it remains within
  the workspace root directory.
intermediaries:
- C-GL-WORKSPACE
entry_points:
- EP-GL-FILE-API-CREATE
- EP-GL-FILE-API-UPDATE
- EP-GL-WORKSPACE-IDE-WRITE
data_flow:
- mode: READ
  concept: C-GL-WORKSPACE
  attribute: workspace_id
  notes: Resolve workspace context from session.
- mode: READ
  concept: C-GL-WORKSPACE
  attribute: workspace_root
  notes: Workspace root directory for boundary assertion.
- mode: READ
  concept: C-GL-FILE
  attribute: file_path
  notes: User-provided file path. Attacker-controlled — must be validated for traversal.
- mode: CREATE
  concept: C-GL-FILE
  attribute: file_content
  notes: File created at validated, canonicalized location within workspace boundary.
trust:
  user_input:
    - "file_path from user input (high sensitivity — traversal vector)"
    - "content from user input"
  validation_points:
    - "Traversal sequence rejection (../, ..\\, encoded variants, null bytes)"
    - "Path canonicalization to absolute path"
    - "Boundary check: canonical path starts with workspace root"
  boundary_crossings:
    - label: "filesystem"
      from: "user input"
      to: "host filesystem"
      notes: "Path validation MUST occur before any filesystem operation"
key_transformations:
  - type: CREATE
    description: >
      User-supplied file_path canonicalized and boundary-checked against the
      workspace root before a file is created at the validated location on the
      host filesystem.
pre_invariants:
- INV-GL-USER-AUTHENTICATED
- INV-GL-WORKSPACE-ACCESS
- INV-GL-PATH-NO-TRAVERSAL
post_invariants:
- INV-GL-WORKSPACE-BOUNDARY
- INV-GL-PATH-CANONICAL
- INV-GL-FILE-CREATED
error_responses:
- code: 400
  condition: file_path contains traversal sequences
  response_body: "Invalid file path"
  related_invariant: INV-GL-PATH-NO-TRAVERSAL
- code: 403
  condition: User lacks workspace write permission
  response_body: "Access denied"
  related_invariant: INV-GL-WORKSPACE-ACCESS
- code: 403
  condition: Canonical path escapes workspace boundary
  response_body: "Path traversal detected"
  related_invariant: INV-GL-WORKSPACE-BOUNDARY
- code: 409
  condition: File already exists (on create, not update)
  response_body: "File already exists"
security_insights:
  red_flags:
    - "User-provided file_path is the primary path traversal vector"
    - "Multiple encoding variants must be handled (URL-encoded, double-encoded, Unicode, null byte)"
  assumptions:
    - "Path canonicalization uses platform-appropriate functions (realpath on Unix)"
    - "All validation occurs before any filesystem operation"
status: ACTIVE
---

## Security Notes

The critical security boundary is between user-provided `file_path` and the
filesystem. All path validation must occur BEFORE any filesystem operation.
Validation must handle: classic traversal (`../`), encoded traversal (`%2e%2e%2f`),
double-encoding, Unicode variants, and null byte injection. Path canonicalization
must use platform-appropriate functions (`realpath` on Unix,
`GetFullPathName` on Windows).
