---
id: I-GL-ISSUE-CREATE-001
name: Create Issue
from_concept: C-GL-USER
to_concept: C-GL-ISSUE
action: CREATE
description: >
  An authenticated project member creates an issue with a title, Markdown
  description, optional assignees, labels, and milestone. The description is
  user-supplied and must be sanitized and HTML-encoded at every downstream
  rendering surface.
entry_points:
- EP-GL-ISSUE-API-CREATE
- EP-GL-ISSUE-WEB-CREATE

data_flow:
- mode: READ
  concept: C-GL-MEMBERSHIP
  attribute: access_level
  notes: Requester must have at least Guest access to create issues.
- mode: CREATE
  concept: C-GL-ISSUE
  attribute: issue_record
  notes: Issue persisted with title, description (Markdown), and metadata.

trust:
  user_input:
    - "title from request body (attacker-controlled)"
    - "description from request body (Markdown; attacker-controlled)"
    - "assignee_ids from request body (array; must be project members)"
    - "labels from request body"
    - "milestone_id from request body"
  validation_points:
    - "Assignee IDs validated as project members to prevent unauthorized disclosure"
    - "Markdown description stored as-is; sanitized only at render time"

key_transformations:
  - type: CREATE
    description: >
      Issue record persisted; Markdown description stored raw for rendering
      by downstream consumers with appropriate sanitization.

pre_invariants:
- INV-GL-USER-AUTHENTICATED
post_invariants:
- INV-GL-ISSUE-CREATED

error_responses:
- code: 400
  condition: Title is missing or empty
  response_body: "Title can't be blank"
- code: 403
  condition: Requester lacks access to create issues
  response_body: "Access denied"

security_insights:
  red_flags:
    - "Issue descriptions are a common XSS vector if Markdown renderer allows raw HTML"
    - "Assignee membership must be validated server-side; web UI restriction alone is insufficient"

status: ACTIVE
---
