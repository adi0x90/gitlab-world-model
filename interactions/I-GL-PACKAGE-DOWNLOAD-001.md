---
id: I-GL-PACKAGE-DOWNLOAD-001
name: Download Package from Registry
from_concept: C-GL-USER
to_concept: C-GL-PACKAGE
action: READ
description: >
  An authenticated or anonymous user (for public projects) downloads a package
  from the GitLab Package Registry. Access control is applied based on project
  visibility and the requester's role. Package file is streamed directly or
  via a redirect to object storage.
entry_points:
- EP-GL-PACKAGE-API-DOWNLOAD

data_flow:
- mode: READ
  concept: C-GL-MEMBERSHIP
  attribute: access_level
  notes: Access control based on project visibility (public = no auth required).
- mode: READ
  concept: C-GL-PACKAGE
  attribute: package_file
  notes: Package file identified by name and version, streamed to client.

trust:
  user_input:
    - "package name and version from URL path"
  validation_points:
    - "Package name and version validated against allowed format to prevent path traversal"
    - "Authorization enforced before redirect to pre-signed storage URL"

key_transformations:
  - type: STATE_CHANGE
    description: >
      Package file streamed to client or redirect issued to object storage
      pre-signed URL.

pre_invariants:
- INV-GL-REPO-READ-AUTHZ
post_invariants:
- INV-GL-REPO-READ-AUTHZ

error_responses:
- code: 403
  condition: Requester lacks download access
  response_body: "Access denied"
- code: 404
  condition: Package or version not found
  response_body: "404 Not found"

status: ACTIVE
---
