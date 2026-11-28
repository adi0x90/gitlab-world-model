---
id: I-GL-ARTIFACT-DOWNLOAD-001
name: Stream Artifact to Client
from_concept: C-GL-USER
to_concept: C-GL-ARTIFACT
action: READ
description: >
  After authorization, the artifact archive is streamed to the client. The
  Content-Disposition header must force a download (not inline rendering) to
  prevent MIME-type confusion. Artifact path parameters must be validated to
  prevent directory traversal when serving individual files from within archives.
entry_points:
- EP-GL-JOB-API-ARTIFACT-DOWNLOAD

data_flow:
- mode: READ
  concept: C-GL-ARTIFACT
  attribute: path
  notes: File path within artifact archive; must be canonicalized and bounded.
- mode: READ
  concept: C-GL-ARTIFACT
  attribute: size
  notes: Size used to set Content-Length header.

trust:
  user_input:
    - "file path within artifact archive from URL params (traversal risk)"
  validation_points:
    - "Artifact file path canonicalized and validated against archive root"
    - "Content-Disposition: attachment enforced to prevent inline HTML rendering"

key_transformations:
  - type: STATE_CHANGE
    description: >
      Artifact file streamed to client with appropriate Content-Type and
      Content-Disposition headers.

pre_invariants:
- INV-GL-ARTIFACT-ACCESS-AUTHORIZED
post_invariants:
- INV-GL-ARTIFACT-ACCESS-AUTHORIZED

error_responses:
- code: 404
  condition: Requested path not found within artifact archive
  response_body: "404 Not found"

security_insights:
  red_flags:
    - "Path traversal within artifact archive (../../../etc/passwd)"
    - "Serving artifact HTML inline without Content-Disposition: attachment enables XSS via crafted artifacts"

status: ACTIVE
---
