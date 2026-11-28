---
id: C-GL-PROJECT
name: GitLab Project/Repository
status: ACTIVE
version: 1.0.0
archetype: Container/Namespace
promise: 'A Project is a container for Git repositories, issues, merge requests, and
  other resources, with access control determining which users can view and modify
  project contents.

  '
attributes:
- name: project_id
  type: string
  description: Unique identifier for the project
  sensitive: false
- name: name
  type: string
  description: Project display name
  sensitive: false
- name: path
  type: string
  description: URL-safe project path (e.g., "my-project")
  sensitive: false
- name: namespace_id
  type: string
  description: Parent group or user namespace
  sensitive: false
- name: visibility
  type: enum
  enum_values:
  - private
  - internal
  - public
  description: Who can view the project
  sensitive: false
- name: owner_id
  type: string
  description: User who owns/created the project
  sensitive: false
- name: description
  type: string
  description: Project description text
  sensitive: false
- name: archived
  type: boolean
  description: Whether project is read-only
  sensitive: false
- name: projectId
  type: string
  description: Unique identifier for the project
  sensitive: false
- name: namespaceId
  type: string
  description: Parent group or user namespace
  sensitive: false
- name: ownerId
  type: string
  description: User who owns/created the project
  sensitive: false
invariants:
- INV-GL-MR-ASSIGNEE-IS-MEMBER
- INV-GL-API-UI-PARITY
entry_points:
- EP-GL-PROJECT-API-CREATE
- EP-GL-PROJECT-API-DELETE
- EP-GL-PROJECT-API-FORK
- EP-GL-PROJECT-API-MEMBER-ADD
- EP-GL-PROJECT-API-MEMBER-REMOVE
- EP-GL-PROJECT-API-READ
- EP-GL-PROJECT-API-UPDATE
- EP-GL-PROJECT-WEB-READ
---

## Atomicity
Composite (contains files, issues, merge requests, members, settings)

## States
- name: active
  description: Normal operational state
- name: archived
  description: Read-only, no modifications allowed

## Security Investigation Candidates
- Unauthorized project access by manipulating visibility checks
- Privilege escalation via addMember with elevated accessLevel
- Bypassing archived status to modify project contents
- Information disclosure from private projects via public forks
- IDOR accessing projects by guessing/incrementing projectId
- Mass enumeration of private project names/paths
- Permission bypass in forked projects (accessing parent's private data)
- Namespace confusion attacks (accessing projects in other groups)
- Removing owner from members[] causing orphaned project

## Notes
Project is the central container concept in GitLab - nearly all other concepts (Files, Issues, MergeRequests) exist within a Project context. CVE-2024-0456 involved merge request assignee restrictions that should have been enforced at the project level. Projects encapsulate access control through the members[] array where each entry has an accessLevel (Guest, Reporter, Developer, Maintainer, Owner). Visibility settings (private/internal/public) are critical security boundaries that must be enforced consistently across all project resources (files, issues, commits, pipelines).
