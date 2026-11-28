---
id: I-GL-REPO-TREE-QUERY-001
name: Query Repository File Tree
from_concept: C-GL-USER
to_concept: C-GL-REPOSITORY
action: READ
description: >
  Returns the directory listing (files, directories, submodules) at a given
  path and Git ref for a project the requester can access. For public projects,
  no authentication is required. For private projects, the requester must hold
  at least Guest access.
entry_points:
- EP-GL-PROJECT-WEB-READ
- EP-GL-FILE-API-READ

data_flow:
- mode: READ
  concept: C-GL-MEMBERSHIP
  attribute: access_level
  notes: Requester must have at least Guest access for private/internal projects.
- mode: READ
  concept: C-GL-REPOSITORY
  attribute: tree_entries
  notes: Directory entries (name, type, id) at the specified path and ref.

trust:
  user_input:
    - "ref from query params (branch name, tag, or commit SHA)"
    - "path from query params (directory path within the repo)"
  validation_points:
    - "Ref must resolve to an existing Git object; invalid refs return 404"
    - "Path must be within the repository root; traversal attempts rejected"

key_transformations:
  - type: STATE_CHANGE
    description: >
      Repository tree listing returned for the specified path and ref;
      no writes occur.

pre_invariants:
- INV-GL-REPO-READ-AUTHZ
post_invariants:
- INV-GL-REPO-READ-AUTHZ

error_responses:
- code: 403
  condition: Requester lacks read access to the project
  response_body: "Access denied"
- code: 404
  condition: Ref or path does not exist in the repository
  response_body: "404 Tree Not Found"

security_insights:
  red_flags:
    - "Ref parameter accepts arbitrary strings; must be resolved via Git, not used in shell commands"
    - "Path traversal via ../  sequences must be rejected or canonicalized"
  assumptions:
    - "Tree listing does not include file contents; separate endpoint required for blob reads"

status: ACTIVE
---
