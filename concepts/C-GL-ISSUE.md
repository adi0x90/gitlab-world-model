---
id: C-GL-ISSUE
name: Issue
status: ACTIVE
version: 1.0.0
archetype: Workflow/Tracker
promise: >
  A project-scoped work item with a Markdown description, optional assignees,
  labels, and milestone. Issue descriptions and titles are attacker-controlled
  input rendered as HTML on every view; XSS sanitization is required at render
  time across all entry points.
attributes:
- name: issue_id
  type: string
  description: Unique identifier for the issue (scoped to project)
  sensitive: false
- name: project_id
  type: reference
  description: Project the issue belongs to
  sensitive: false
- name: title
  type: string
  description: Issue title (user-supplied, attacker-controlled)
  sensitive: false
- name: description
  type: string
  description: Issue body in Markdown (user-supplied, attacker-controlled)
  sensitive: true
- name: author_id
  type: reference
  description: User who created the issue
  sensitive: false
- name: assignee_ids
  type: array
  description: Users assigned to work on the issue
  sensitive: false
- name: labels
  type: array
  description: Label names applied to the issue
  sensitive: false
- name: state
  type: enum
  enum_values:
  - opened
  - closed
  description: Whether the issue is open or closed
  sensitive: false
invariants:
- INV-GL-USER-AUTHENTICATED
- INV-GL-HTML-OUTPUT-CONTEXT-ENCODING-ENFORCED
entry_points:
- EP-GL-ISSUE-API-CREATE
- EP-GL-ISSUE-API-READ
- EP-GL-ISSUE-WEB-CREATE
---
