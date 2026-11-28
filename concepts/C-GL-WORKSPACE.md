---
id: C-GL-WORKSPACE
name: Cloud Development Environment
status: ACTIVE
version: 1.0.0
archetype: Container/Environment
promise: >
  A Workspace is a provisioned, isolated development environment whose creation
  depends on authorized actor context and validated devfile-derived configuration,
  with strict filesystem boundaries preventing escape to the host system.
attributes:
- name: workspace_id
  type: string
  description: Unique identifier for the workspace instance
  sensitive: false
- name: project_id
  type: string
  description: Reference to the GitLab project this workspace belongs to
  sensitive: false
- name: owner_id
  type: string
  description: User who created and owns this workspace
  sensitive: false
- name: root_path
  type: string
  description: Base directory path for the workspace filesystem
  sensitive: true
- name: status
  type: enum
  enum_values:
  - creating
  - active
  - stopped
  - terminated
  description: Current operational state of the workspace
  sensitive: false
- name: config_url
  type: string
  description: URL to workspace configuration file
  sensitive: false
- name: timeout
  type: integer
  description: Maximum idle time before automatic termination (seconds)
  sensitive: false
- name: workspaceId
  type: string
  description: Unique identifier for the workspace instance
  sensitive: false
- name: projectId
  type: string
  description: Reference to the GitLab project this workspace belongs to
  sensitive: false
- name: ownerId
  type: string
  description: User who created and owns this workspace
  sensitive: false
- name: rootPath
  type: string
  description: Base directory path for the workspace filesystem
  sensitive: true
- name: configUrl
  type: string
  description: URL to workspace configuration file
  sensitive: false
- name: namespace
  type: string
  description: Kubernetes namespace for workspace isolation
  sensitive: false
- name: desired_state
  type: enum
  enum_values: [running, stopped, terminated]
  description: User-requested target state for the workspace
  sensitive: false
- name: actual_state
  type: enum
  enum_values: [creating, running, stopping, stopped, failed, terminated]
  description: Current runtime state of the workspace
  sensitive: false
invariants:
- INV-GL-PATH-NO-TRAVERSAL
- INV-GL-PATH-CANONICAL
- INV-GL-WORKSPACE-BOUNDARY
- INV-GL-WORKSPACE-CHROOT
- INV-GL-WORKSPACE-WRITE-MINIMAL
- INV-GL-WS-CONFIG-TRUST
- INV-GL-WORKSPACE-CREATE-AUTHORIZED
- INV-GL-WORKSPACE-AGENT-NAMESPACE-MATCH
- INV-GL-WORKSPACE-PROVISION-CONFINED-ROOT
- INV-GL-WORKSPACE-PROVISION-LEAST-PRIVILEGE
- INV-GL-WORKSPACE-CONFIG-BOUNDARY-ENFORCED
entry_points:
- EP-GL-WORKSPACE-API-CREATE
- EP-GL-WORKSPACE-API-DELETE
- EP-GL-WORKSPACE-API-EXECUTE
- EP-GL-WORKSPACE-API-READ
- EP-GL-WORKSPACE-API-STOP
- EP-GL-WORKSPACE-API-WRITE
- EP-GL-WORKSPACE-IDE-WRITE
- EP-GL-GQL-WORKSPACE-CREATE
- EP-GL-INTERNAL-WORKSPACE-CREATE
---

## Atomicity
Composite (contains files, processes, configurations)

## States (actual_state lifecycle)
- name: creating
  description: Workspace being provisioned
- name: running
  description: Running and accessible (mapped from "active")
- name: stopping
  description: Transitioning to stopped state
- name: stopped
  description: Paused, can be resumed
- name: failed
  description: Provisioning or runtime failure
- name: terminated
  description: Permanently destroyed

## Security Investigation Candidates

- Path traversal via writeFile with ".." sequences bypassing rootPath boundary
- Arbitrary file write to sensitive system locations (/etc/passwd, SSH keys)
- Config URL pointing to attacker-controlled server with malicious commands
- Command injection via execute() with unsanitized parameters
- Resource exhaustion by creating many workspaces without termination
- Privilege escalation by modifying workspace config after creation
- Reading files from other users' workspaces via path manipulation

## Notes

Workspaces are GitLab's cloud-based development environments (similar to GitHub Codespaces).
CVE-2024-0402 involved a vulnerability where workspace file operations could write outside
the intended directory boundary, potentially overwriting critical system files or accessing
sensitive data from other workspaces. Defense requires multiple layers: input validation
(reject traversal sequences), processing (canonicalize paths), authorization (verify within
boundary), and system isolation (namespace/chroot containment).
