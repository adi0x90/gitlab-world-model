---
id: I-GL-CONTAINER-PULL-001
name: Pull Container Image from Registry
from_concept: C-GL-USER
to_concept: C-GL-CONTAINER-IMAGE
action: READ
description: >
  An authenticated client (or Docker daemon) retrieves an image manifest and
  layer blobs from the GitLab Container Registry. For public projects, pull
  may be allowed without a JWT. For private projects, a pull-scoped JWT is
  required.
entry_points:
- EP-GL-CONTAINER-REGISTRY-PULL

data_flow:
- mode: READ
  concept: C-GL-SESSION
  attribute: session_token
  notes: Registry JWT; may be absent for public images.
- mode: READ
  concept: C-GL-CONTAINER-IMAGE
  attribute: manifest
  notes: Manifest returned for the requested tag or digest.
- mode: READ
  concept: C-GL-CONTAINER-IMAGE
  attribute: layers
  notes: Layer blobs streamed to the client identified by digest.

trust:
  user_input:
    - "image name and tag or digest from URL path"
  validation_points:
    - "JWT scope verified for pull access to the specific repository"
    - "Layer digest verified after transfer for integrity"

key_transformations:
  - type: STATE_CHANGE
    description: >
      Image manifest and layer blobs returned to the pulling client.

pre_invariants:
- INV-GL-GIT-CLIENT-AUTHORIZED
post_invariants:
- INV-GL-GIT-CLIENT-AUTHORIZED

error_responses:
- code: 401
  condition: JWT required but missing
  response_body: "unauthorized"
- code: 404
  condition: Image tag or digest not found
  response_body: "MANIFEST_UNKNOWN"

status: ACTIVE
---
