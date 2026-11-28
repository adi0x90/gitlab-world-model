---
id: C-GL-COMMIT
name: Git Commit
status: ACTIVE
version: 1.0.0
archetype: Data/Immutable
promise: >
  An immutable Git commit object containing author metadata and a tree
  snapshot. Commit messages and author fields (name, email) are attacker-
  controlled and must be HTML-encoded before display. Author attribution links
  to GitLab user profiles via username matching.
attributes:
- name: sha
  type: string
  description: Commit SHA (content-addressed, immutable)
  sensitive: false
- name: message
  type: string
  description: Commit message (attacker-controlled, requires HTML encoding)
  sensitive: false
- name: author_name
  type: string
  description: Git author name field (attacker-controlled)
  sensitive: false
- name: author_email
  type: string
  description: Git author email field (attacker-controlled)
  sensitive: false
- name: authored_date
  type: timestamp
  description: When the commit was authored
  sensitive: false
- name: project_id
  type: reference
  description: Project the commit belongs to
  sensitive: false
invariants:
- INV-GL-HTML-OUTPUT-CONTEXT-ENCODING-ENFORCED
entry_points:
- EP-GL-REPO-API-COMMIT-READ
- EP-GL-FEED-PROJECT-COMMITS
---
