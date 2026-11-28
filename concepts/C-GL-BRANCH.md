---
id: C-GL-BRANCH
name: Git Branch
status: ACTIVE
version: 1.0.0
archetype: State/Reference
promise: >
  A named Git reference pointing to a commit. Branch names are attacker-
  controlled and must be validated for format (no path traversal characters,
  null bytes, or reserved names). Protected branches have additional write
  restrictions enforced by the service layer regardless of entry point.
attributes:
- name: name
  type: string
  description: Branch name (attacker-controlled, must be validated)
  sensitive: false
- name: commit_sha
  type: string
  description: SHA of the commit the branch points to
  sensitive: false
- name: project_id
  type: reference
  description: Project the branch belongs to
  sensitive: false
- name: protected
  type: boolean
  description: Whether the branch has push/merge restrictions
  sensitive: false
- name: default
  type: boolean
  description: Whether this is the default branch
  sensitive: false
invariants:
- INV-GL-USER-AUTHENTICATED
- INV-GL-BRANCH-EXISTS
entry_points:
- EP-GL-REPO-API-BRANCH-CREATE
- EP-GL-REPO-API-BRANCH-DELETE
- EP-GL-REPO-API-PUSH
---
