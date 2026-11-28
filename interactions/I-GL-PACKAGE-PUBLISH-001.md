---
id: I-GL-PACKAGE-PUBLISH-001
name: Publish Package to Registry
from_concept: C-GL-USER
to_concept: C-GL-PACKAGE
action: CREATE
description: >
  After metadata validation, the package file is stored in the GitLab Package
  Registry for the project. The package is immediately available to authorized
  consumers. Package files are stored in object storage and referenced by
  metadata records.
entry_points:
- EP-GL-PACKAGE-API-PUBLISH

data_flow:
- mode: READ
  concept: C-GL-USER
  attribute: user_id
  notes: Package is published under the authenticated user's identity.
- mode: CREATE
  concept: C-GL-PACKAGE
  attribute: package_record
  notes: Package metadata record created in the database.
- mode: CREATE
  concept: C-GL-PACKAGE
  attribute: package_file
  notes: Package file stored in object storage.

trust:
  user_input:
    - "package file content (arbitrary binary; metadata already validated)"
  validation_points:
    - "File checksum verified after upload for integrity"
    - "Package metadata already validated by prior metadata-validation step"

key_transformations:
  - type: CREATE
    description: >
      Package record and file created; package is immediately downloadable
      by authorized project members.

pre_invariants:
- INV-GL-USER-AUTHENTICATED
- INV-GL-PACKAGE-METADATA-VALID
post_invariants:
- INV-GL-PACKAGE-PUBLISHED
related_interactions:
  - I-GL-PACKAGE-VALIDATE-001

error_responses:
- code: 503
  condition: Object storage unavailable
  response_body: "Service unavailable"

status: ACTIVE
---
