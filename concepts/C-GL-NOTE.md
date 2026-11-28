---
id: C-GL-NOTE
name: Note (Comment)
status: ACTIVE
version: 1.0.0
archetype: Workflow/Discussion
promise: >
  A Markdown comment attached to an issue, merge request, or commit. Note
  bodies are attacker-controlled input rendered as HTML for all viewers;
  Markdown sanitization and context-aware HTML encoding must be applied at
  every render surface.
attributes:
- name: note_id
  type: string
  description: Unique identifier for the note
  sensitive: false
- name: noteable_type
  type: enum
  enum_values:
  - Issue
  - MergeRequest
  - Commit
  description: The type of object the note is attached to
  sensitive: false
- name: noteable_id
  type: reference
  description: ID of the object being commented on
  sensitive: false
- name: author_id
  type: reference
  description: User who created the note
  sensitive: false
- name: body
  type: string
  description: Note content in Markdown (user-supplied, attacker-controlled)
  sensitive: true
- name: created_at
  type: timestamp
  description: When the note was created
  sensitive: false
invariants:
- INV-GL-USER-AUTHENTICATED
- INV-GL-HTML-OUTPUT-CONTEXT-ENCODING-ENFORCED
entry_points:
- EP-GL-NOTE-API-CREATE
- EP-GL-NOTE-WEB-CREATE
---
