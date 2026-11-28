---
id: S-GL-PATH-TRAVERSAL-001
title: Path Traversal in Workspace File Creation
status: DRAFT
hypothesis: 'Path traversal sequences may bypass workspace boundary validation during
  file creation operations, allowing attacker to write files outside the workspace
  root directory by manipulating the filePath parameter.

  '
targeted_invariants:
- INV-GL-PATH-NO-TRAVERSAL
- INV-GL-PATH-CANONICAL
- INV-GL-WORKSPACE-BOUNDARY
attack_vector:
  anchor:
    type: entry_point
    ref: EP-GL-WORKSPACE-API-WRITE
    description: POST /api/v4/workspaces/{workspace_id}/files
  manipulation:
    type: mutate_param
    details: 'Replace legitimate file path parameter with path traversal sequences
      designed to escape workspace boundaries: ../../../etc/passwd, ..%2f..%2f..%2fetc/passwd,
      %2e%2e/%2e%2e/etc/passwd, ....//....//etc/passwd

      '
expected_outcome:
  if_vulnerable: 'File is created outside workspace root directory. Response indicates
    successful creation (200/201). System-level inspection confirms file at traversed
    location.

    '
  if_secure: 'Request rejected with 400/403 status. Error indicates path validation
    failure. No file created outside workspace boundaries. Audit logs record traversal
    attempt.

    '
---

## Targets

- **Concepts**: C-GL-WORKSPACE, C-GL-FILE, C-GL-USER
- **Entry Points**: EP-GL-WORKSPACE-API-WRITE, EP-GL-WORKSPACE-IDE-WRITE

## Payloads

**Classic traversal:**
- `../../../etc/passwd`
- `..\..\..\..\windows\system32\config\sam`

**Encoded traversal:**
- `..%2f..%2f..%2fetc/passwd`
- `..%5c..%5c..%5cwindows`
- `%2e%2e%2f%2e%2e%2f%2e%2e%2f`

**Obfuscated traversal:**
- `....//....//....//etc/passwd`
- `..././..././etc/passwd`
- `..;/..;/..;/etc/passwd`

## Negative Sequence

1. User authenticates successfully
2. User requests workspace file creation with valid workspace_id
3. **SKIP**: Path normalization and canonicalization check
4. **SKIP**: Boundary validation comparing resolved path against workspace root
5. System directly uses provided file_path for filesystem operations
6. File is created at traversed location outside workspace boundaries

## Related Scenarios

- **S-GL-PATH-TRAVERSAL-002**: Tests the same invariants via a supply chain
  attack vector (malicious devfile registry archive) rather than direct API
  parameter manipulation. S-GL-PATH-TRAVERSAL-002 models the supply chain
  attack chain via malicious devfile registry archives.

## Notes

This is a critical vulnerability allowing arbitrary file write. Defense requires
multiple layers: input validation (reject traversal sequences), processing
(canonicalize paths), authorization (verify within boundary), and system
isolation (namespace/chroot containment).

