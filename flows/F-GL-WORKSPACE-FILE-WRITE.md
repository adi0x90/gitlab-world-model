---
id: F-GL-WORKSPACE-FILE-WRITE
name: Workspace File Write with Path Traversal Prevention
actor: C-GL-USER
goal: >
  Write a user-supplied file to the workspace filesystem after rejecting
  traversal sequences, canonicalizing the path, and asserting workspace
  boundary containment.
trigger:
  type: api_call
  description: User submits a file write request (path + content) to a workspace.
preconditions:
  - type: invariant
    invariant: INV-GL-USER-AUTHENTICATED
    description: Actor has a valid authenticated session.
  - type: invariant
    invariant: INV-GL-WORKSPACE-ACCESS
    description: Actor has write access to the target workspace.
  - type: invariant
    invariant: INV-GL-PATH-NO-TRAVERSAL
    description: Path traversal sequences must be rejected before any filesystem operation.
steps:
  - order: 1
    actor: C-GL-USER
    interaction: I-GL-WORKSPACE-FILE-WRITE-001
    purpose: >
      Validate user-supplied file_path for traversal sequences, canonicalize
      to an absolute path, and assert the canonical path is within the
      workspace root.
    pre:
      - INV-GL-USER-AUTHENTICATED
      - INV-GL-WORKSPACE-ACCESS
      - INV-GL-PATH-NO-TRAVERSAL
    post:
      - INV-GL-PATH-CANONICAL
      - INV-GL-WORKSPACE-BOUNDARY
  - order: 2
    actor: C-GL-WORKSPACE
    interaction: I-GL-FILE-CREATE-001
    purpose: >
      Atomically write content bytes to the validated canonical path with a
      final boundary assertion as defense-in-depth before the filesystem write.
    pre:
      - INV-GL-PATH-CANONICAL
      - INV-GL-WORKSPACE-BOUNDARY
      - INV-GL-WORKSPACE-WRITABLE
    post:
      - INV-GL-FILE-LOCATION-VALID
      - INV-GL-FILE-WITHIN-WORKSPACE
postconditions:
  - type: invariant
    invariant: INV-GL-FILE-WITHIN-WORKSPACE
    description: Written file is located within workspace root directory.
  - type: invariant
    invariant: INV-GL-WORKSPACE-BOUNDARY
    description: No file write escaped the workspace boundary.
status: ACTIVE
---

## Trust Boundary

The trust boundary crossing occurs between step 1 (application-layer validation)
and step 2 (host filesystem write). Step 1 must fully validate and canonicalize
the path before step 2 executes any filesystem operation. Step 2's boundary
assertion is defense-in-depth — it guards against validation bypasses in step 1
but does not replace it.

## Related Artifacts

- **Scenario**: S-GL-PATH-TRAVERSAL-001
