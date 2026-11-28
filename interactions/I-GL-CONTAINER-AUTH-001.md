---
id: I-GL-CONTAINER-AUTH-001
name: Authenticate to Container Registry
from_concept: C-GL-USER
to_concept: C-GL-CONTAINER-IMAGE
action: READ
description: >
  The Docker client requests a short-lived JWT bearer token from the GitLab
  auth service, scoped to the requested registry namespace and operation
  (pull/push). The JWT is verified by the registry on subsequent push/pull
  calls. Credentials may be a GitLab PAT, CI_JOB_TOKEN, or deploy token.
entry_points:
- EP-GL-CONTAINER-REGISTRY-AUTH

data_flow:
- mode: READ
  concept: C-GL-MEMBERSHIP
  attribute: access_level
  notes: Access level determines whether pull-only or push access is granted.
- mode: READ
  concept: C-GL-USER
  attribute: user_id
  notes: Identity of the credential holder used to scope the JWT.
- mode: CREATE
  concept: C-GL-SESSION
  attribute: session_token
  notes: Short-lived registry JWT issued (not a GitLab session cookie).

trust:
  user_input:
    - "HTTP Authorization header with credentials (PAT, job token, or deploy token)"
    - "scope parameter (requested access scope: repository:name:pull or push)"
  validation_points:
    - "Credentials verified before any JWT is issued"
    - "JWT scope is narrowed to what the authenticated identity is allowed"
    - "JWT lifetime is short (minutes, not hours)"

key_transformations:
  - type: CREATE
    description: >
      Short-lived JWT bearer token issued, scoped to the requested repository
      and operations; used for authenticated container push and pull.

pre_invariants:
- INV-GL-USER-AUTHENTICATED
post_invariants:
- INV-GL-GIT-CLIENT-AUTHORIZED
related_interactions:
  - I-GL-CONTAINER-PUSH-001
  - I-GL-CONTAINER-PULL-001

error_responses:
- code: 401
  condition: Credentials are missing or invalid
  response_body: "unauthorized: Invalid credentials"
- code: 403
  condition: Authenticated user lacks the requested scope (e.g., push to read-only project)
  response_body: "denied: requested access to the resource is denied"

status: ACTIVE
---
