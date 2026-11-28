---
id: I-GL-PACKAGE-VALIDATE-001
name: Validate Package Metadata Before Publish
from_concept: C-GL-USER
to_concept: C-GL-PACKAGE
action: READ
description: >
  Before a package is stored, its metadata (name, version, format-specific
  fields) is validated: name and version must conform to the package format's
  rules, the version must not already exist for the project namespace, and
  file size must be within configured limits.
entry_points:
- EP-GL-PACKAGE-API-PUBLISH

data_flow:
- mode: READ
  concept: C-GL-PACKAGE
  attribute: name
  notes: Name validated against format-specific regex (npm, PyPI, Maven, etc.).
- mode: READ
  concept: C-GL-PACKAGE
  attribute: version
  notes: Version validated for format and uniqueness within the project namespace.
- mode: READ
  concept: C-GL-MEMBERSHIP
  attribute: access_level
  notes: Requester must have at least Developer access to publish packages.

trust:
  user_input:
    - "package name from request body or URL (attacker-controlled)"
    - "package version from request body (attacker-controlled)"
    - "package metadata fields (format-specific; attacker-controlled)"
  validation_points:
    - "Name and version validated against format-specific allowlist regex"
    - "Version uniqueness checked within the project namespace"
    - "Package file size within configured instance limit"

key_transformations:
  - type: STATE_CHANGE
    description: >
      Package metadata validated; if valid, package is accepted for storage.

pre_invariants:
- INV-GL-USER-AUTHENTICATED
post_invariants:
- INV-GL-PACKAGE-METADATA-VALID
related_interactions:
  - I-GL-PACKAGE-PUBLISH-001

error_responses:
- code: 400
  condition: Package name or version does not match format requirements
  response_body: "package name is invalid"
- code: 409
  condition: Package version already exists for this project
  response_body: "Package version already exists"
- code: 403
  condition: Requester lacks publish permission
  response_body: "Access denied"

status: ACTIVE
---
