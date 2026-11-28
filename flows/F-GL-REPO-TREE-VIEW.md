---
id: F-GL-REPO-TREE-VIEW
name: Repository Tree View with Last-Commit Attribution
actor: C-GL-USER
goal: >
  Allow an authorized user to browse the file tree of a repository at a given
  ref, with each entry annotated with the last commit SHA and author
  attribution resolved to GitLab user profiles.
trigger:
  type: user_action
  description: User navigates to the repository file tree at a specific branch or tag.
preconditions:
  - type: invariant
    invariant: INV-GL-REPO-READ-AUTHZ
    description: Actor is authorized to read the repository (project visibility + membership check).
steps:
  - order: 1
    actor: C-GL-USER
    interaction: I-GL-REPO-TREE-QUERY-001
    purpose: >
      Retrieve the directory listing (files, directories, submodules) at the
      specified path and ref, bounded by project access controls.
    pre:
      - INV-GL-REPO-READ-AUTHZ
    post:
      - INV-GL-REPO-READ-AUTHZ
  - order: 2
    actor: C-GL-USER
    interaction: I-GL-COMMIT-QUERY-001
    purpose: >
      Fetch the last commit for each tree entry to display modification date
      and author; resolve commit email to linked GitLab user profiles with
      HTML-encoded output.
    pre:
      - INV-GL-REPO-READ-AUTHZ
    post:
      - INV-GL-HTML-OUTPUT-CONTEXT-ENCODING-ENFORCED
postconditions:
  - type: invariant
    invariant: INV-GL-HTML-OUTPUT-CONTEXT-ENCODING-ENFORCED
    description: All commit metadata displayed in the tree listing is context-encoded.
status: ACTIVE
---
