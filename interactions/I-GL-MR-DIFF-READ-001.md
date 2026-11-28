---
id: I-GL-MR-DIFF-READ-001
name: Read Merge Request Diff for Review
from_concept: C-GL-USER
to_concept: C-GL-MERGE-REQUEST
action: READ
description: >
  A reviewer reads the diff of a merge request (file-by-file changes between
  source and target branch). Diff content includes lines of code contributed
  by the MR author. Diff lines rendered in HTML must be context-encoded.
  Large diffs may be truncated to protect against DoS.
entry_points:
- EP-GL-MR-API-READ
- EP-GL-MR-WEB-READ

data_flow:
- mode: READ
  concept: C-GL-MEMBERSHIP
  attribute: access_level
  notes: Requester must have at least Reporter access to view MR diffs.
- mode: READ
  concept: C-GL-MERGE-REQUEST
  attribute: diff_refs
  notes: Base and head SHAs used to compute the diff.
- mode: READ
  concept: C-GL-REPOSITORY
  attribute: diff_content
  notes: File changes between source and target; may contain attacker-controlled code.

trust:
  user_input:
    - "MR IID and project ID from URL params"
  validation_points:
    - "Access level verified before diff is served"
    - "Diff size bounded to prevent DoS via extremely large changesets"

key_transformations:
  - type: STATE_CHANGE
    description: >
      Diff computed and returned for display; diff lines rendered as HTML with
      context-appropriate encoding applied.

pre_invariants:
- INV-GL-USER-AUTHENTICATED
- INV-GL-REPO-READ-AUTHZ
post_invariants:
- INV-GL-HTML-OUTPUT-CONTEXT-ENCODING-ENFORCED

error_responses:
- code: 403
  condition: Requester lacks read access to the project
  response_body: "Access denied"
- code: 404
  condition: MR does not exist in the project
  response_body: "404 Not found"

security_insights:
  red_flags:
    - "Diff lines contain attacker-controlled code; HTML rendering must encode all code content"
    - "Diff expansion endpoints must re-apply access checks"

status: ACTIVE
---
