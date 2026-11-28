---
id: I-GL-CONTAINER-PUSH-001
name: Push Container Image to Registry
from_concept: C-GL-USER
to_concept: C-GL-CONTAINER-IMAGE
action: CREATE
description: >
  An authenticated client pushes Docker/OCI image layers and a manifest to
  the GitLab Container Registry using the OCI Distribution Specification.
  Each layer is uploaded separately and the manifest references layers by
  content digest. Image names and tags are attacker-controlled and must be
  validated against the project namespace.
entry_points:
- EP-GL-CONTAINER-REGISTRY-PUSH

data_flow:
- mode: READ
  concept: C-GL-SESSION
  attribute: session_token
  notes: Registry JWT must carry push scope for this repository.
- mode: CREATE
  concept: C-GL-CONTAINER-IMAGE
  attribute: layers
  notes: Image layer blobs stored identified by content digest.
- mode: CREATE
  concept: C-GL-CONTAINER-IMAGE
  attribute: manifest
  notes: OCI manifest referencing layers and image metadata stored.

trust:
  user_input:
    - "image name and tag from URL path (attacker-controlled)"
    - "layer content (arbitrary binary; validated only by digest integrity)"
    - "manifest JSON (attacker-controlled schema)"
  validation_points:
    - "JWT scope verified for push access to the specific repository"
    - "Image name must be within the authorized project namespace"
    - "Layer digest verified after upload for integrity"
    - "Manifest size bounded"

key_transformations:
  - type: CREATE
    description: >
      Image layers and manifest stored in the registry; image tag created or
      updated pointing to the new manifest.

pre_invariants:
- INV-GL-GIT-CLIENT-AUTHORIZED
post_invariants:
- INV-GL-CONTAINER-IMAGE-STORED

error_responses:
- code: 401
  condition: JWT is missing or expired
  response_body: "unauthorized"
- code: 403
  condition: Push scope not granted for this repository
  response_body: "denied"
- code: 400
  condition: Layer digest mismatch
  response_body: "DIGEST_INVALID"

status: ACTIVE
---
