---
id: I-GL-ARCHIVE-EXTRACT-001
name: Extract Archive into Workspace
status: ACTIVE
from_concept: C-GL-ARCHIVE
to_concept: C-GL-FILE
action: CREATE
entry_points:
- EP-GL-WORKSPACE-API-CREATE
data_flow:
- mode: READ
  concept: C-GL-ARCHIVE
  attribute: entry_paths
  notes: File paths from archive entries (attacker-controlled, may contain traversal).
- mode: READ
  concept: C-GL-WORKSPACE
  attribute: rootPath
  notes: Workspace root directory — the extraction boundary.
- mode: CREATE
  concept: C-GL-FILE
  attribute: path
  notes: One file created per archive entry within workspace boundary.
- mode: WRITE
  concept: C-GL-FILE
  attribute: content
  notes: File content from archive entry.
key_transformations:
  - type: CREATE
    description: >
      Archive entry paths mapped to filesystem paths and written as files;
      each entry name becomes the write destination, making entry-path sanitization
      the critical safety gate before any filesystem operation.
pre_invariants:
- INV-GL-ARCHIVE-ENTRY-BOUNDARY-ENFORCED
- INV-GL-PATH-TRAVERSAL-SEQUENCES-REJECTED
- INV-GL-PATH-CANONICAL
post_invariants:
- INV-GL-ARCHIVE-EXTRACTION-BOUNDARY-ENFORCED
- INV-GL-WORKSPACE-BOUNDARY
- INV-GL-FILE-WITHIN-WORKSPACE
related_interactions:
  - I-GL-FILE-CREATE-001
  - I-GL-WORKSPACE-FILE-WRITE-001
error_responses:
- code: 400
  condition: Archive entry contains path traversal sequence
  response_body: 'Path traversal detected in archive entry'
  related_invariant: INV-GL-ARCHIVE-ENTRY-BOUNDARY-ENFORCED
- code: 400
  condition: Resolved entry path escapes workspace boundary
  response_body: 'Archive extraction blocked: file outside workspace boundary'
  related_invariant: INV-GL-ARCHIVE-EXTRACTION-BOUNDARY-ENFORCED
- code: 400
  condition: Archive entry is a symlink pointing outside boundary
  response_body: 'Archive extraction blocked: symlink escape detected'
  related_invariant: INV-GL-ARCHIVE-ENTRY-BOUNDARY-ENFORCED
- code: 413
  condition: Archive total uncompressed size exceeds limit
  response_body: 'Archive too large'
  related_invariant: INV-GL-ARCHIVE-SIZE-BOUNDED
---

## Trust Boundaries

- **Untrusted Archive Content → Host Filesystem**: Archive entry paths are
  fully attacker-controlled and reach the host filesystem through the extraction
  operation. Without validation, an entry named
  `../../../../var/opt/gitlab/.ssh/authorized_keys` writes directly to that
  host path.

## Negative Sequence (Attack Pattern)

1. Archive received from attacker-controlled registry
2. System iterates archive entries
3. **SKIP**: No traversal sequence check on entry paths
4. **SKIP**: No absolute path rejection
5. **SKIP**: No path canonicalization before boundary check
6. **SKIP**: No boundary check (resolved path vs workspace root)
7. System writes entry to resolved path outside workspace boundary
8. Attacker-supplied key material overwrites a privileged file
9. Attacker gains unauthorized access to the host

## Security Notes

The `registry-support` library extracted tar entries without path validation
in versions that predate the boundary-enforcement fix.

Defense requires checking EVERY entry in the archive individually:

1. **Reject traversal sequences**: `../`, `..\`, URL-encoded variants
2. **Reject absolute paths**: Entries must be relative
3. **Reject dangerous symlinks**: Symlink targets must resolve within boundary
4. **Canonicalize**: Use `realpath()` or equivalent after joining with workspace root
5. **Boundary assertion**: `canonical_path.startsWith(workspace_root + "/")`
6. **Reject hardlinks**: Hardlink targets must also be within boundary

The validation must happen BEFORE the file is written. The order matters:
reject traversal → canonicalize → boundary check → write.

This interaction shares invariants with I-GL-FILE-CREATE-001 and
I-GL-WORKSPACE-FILE-WRITE-001. The same boundary enforcement applies whether
files are created via direct API, Web IDE, or archive extraction.

## Related Artifacts

- **Flow**: F-GL-WORKSPACE-PROVISION (step 4)
- **Previous interaction**: I-GL-REGISTRY-FETCH-001
- **Shared invariants with**: I-GL-FILE-CREATE-001, I-GL-WORKSPACE-FILE-WRITE-001
- **Scenario**: S-GL-PATH-TRAVERSAL-002
