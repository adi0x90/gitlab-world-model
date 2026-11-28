---
id: I-GL-FILE-CREATE-001
name: Workspace Creates File on Filesystem
from_concept: C-GL-WORKSPACE
to_concept: C-GL-FILE
action: CREATE
description: >
  The workspace component creates a file on the filesystem after path validation.
  This is the internal operation that executes after user input has been validated
  and canonicalized.
entry_points:
- EP-GL-WORKSPACE-API-WRITE
- EP-GL-FILE-API-CREATE
data_flow:
- mode: READ
  concept: C-GL-WORKSPACE
  attribute: workspace_root
  notes: Workspace root directory for boundary assertion.
- mode: READ
  concept: C-GL-FILE
  attribute: canonical_path
  notes: Already-validated canonical path from path_validator.
- mode: CREATE
  concept: C-GL-FILE
  attribute: file_content
  notes: Atomic write of content bytes to filesystem.
- mode: WRITE
  concept: C-GL-FILE
  attribute: permissions
  notes: Apply file permissions from workspace config.
trust:
  user_input:
    - "content bytes (sanitized, originally from user input)"
  validation_points:
    - "Final boundary assertion: canonical_path.startswith(workspace_root)"
    - "Path already canonicalized by upstream validator"
  boundary_crossings:
    - label: "filesystem"
      from: "application"
      to: "host filesystem"
      notes: "Writes to host filesystem — boundary assertion is defense-in-depth"
key_transformations:
  - type: CREATE
    description: >
      Content bytes atomically written to the filesystem at an already-canonicalized
      path; the final boundary assertion (canonical_path starts with workspace_root)
      is the last defense-in-depth gate before the write lands on disk.
pre_invariants:
- INV-GL-PATH-CANONICAL
- INV-GL-WORKSPACE-BOUNDARY
- INV-GL-WORKSPACE-WRITABLE
post_invariants:
- INV-GL-FILE-LOCATION-VALID
- INV-GL-FILE-WITHIN-WORKSPACE
- INV-GL-FILE-PERMISSIONS-SET
error_responses:
- code: 403
  condition: canonical_path does not start with workspace_root
  response_body: "Security assertion failed: path boundary violation"
  related_invariant: INV-GL-WORKSPACE-BOUNDARY
- code: 500
  condition: Filesystem write fails (I/O error)
  response_body: "Failed to create file"
- code: 413
  condition: Workspace storage quota exceeded
  response_body: "Storage quota exceeded"
security_insights:
  red_flags:
    - "Final filesystem write — boundary assertion is last line of defense"
    - "Assertion failure indicates bug in validation layer or attempted bypass"
  assumptions:
    - "Path has been canonicalized by upstream I-GL-WORKSPACE-FILE-WRITE"
    - "workspace_root is an absolute path set by trusted config"
status: ACTIVE
---

## Security Notes

This interaction represents the final filesystem operation. Even though path validation should have occurred earlier (in I-GL-WORKSPACE-FILE-WRITE), defense-in-depth requires a final assertion that the canonical_path is within workspace_root. This assertion should use string prefix matching on absolute paths. The assertion failure should be logged as a security event since it indicates either a bug in the validation layer or an attempted bypass.
