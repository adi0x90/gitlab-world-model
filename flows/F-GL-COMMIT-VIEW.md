---
id: F-GL-COMMIT-VIEW
name: Commit History View with Author Attribution
actor: C-GL-USER
goal: >
  Allow an authorized user to view the commit history for a repository ref,
  with commit author metadata resolved to linked GitLab user profiles and
  all attacker-controlled commit fields context-encoded before display.
trigger:
  type: user_action
  description: User navigates to the commit log for a branch, tag, or commit range.
preconditions:
  - type: invariant
    invariant: INV-GL-REPO-READ-AUTHZ
    description: Actor is authorized to read the repository commit history.
steps:
  - order: 1
    actor: C-GL-USER
    interaction: I-GL-COMMIT-QUERY-001
    purpose: >
      Retrieve a paginated list of commits for the specified ref, with bounded
      pagination parameters; commit author fields are attacker-controlled and
      must be encoded at render.
    pre:
      - INV-GL-REPO-READ-AUTHZ
    post:
      - INV-GL-REPO-READ-AUTHZ
  - order: 2
    actor: C-GL-BLOB-VIEWER
    interaction: I-GL-USERNAME-DISPLAY-001
    purpose: >
      Resolve commit author email to a GitLab user profile link and render
      the author username with context-aware HTML encoding applied to all
      attacker-controlled fields.
    pre:
      - INV-GL-HTML-OUTPUT-CONTEXT-ENCODING-ENFORCED
    post:
      - INV-GL-HTML-OUTPUT-CONTEXT-ENCODING-ENFORCED
postconditions:
  - type: invariant
    invariant: INV-GL-HTML-OUTPUT-CONTEXT-ENCODING-ENFORCED
    description: All commit author fields (name, email, message) context-encoded before display.
status: ACTIVE
---
