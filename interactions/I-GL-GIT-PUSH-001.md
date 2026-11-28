---
id: I-GL-GIT-PUSH-001
name: Receive Git Push and Update Repository Refs
from_concept: C-GL-USER
to_concept: C-GL-REPOSITORY
action: UPDATE
description: >
  After authentication, the Git client sends a pack-file containing new objects
  and a ref-update directive. The service validates the push (protected branch
  rules, force-push restrictions, hook results) and updates refs if all checks
  pass.
entry_points:
- EP-GL-REPO-API-PUSH

data_flow:
- mode: READ
  concept: C-GL-BRANCH
  attribute: protected
  notes: Protected branches may block force-push or require additional approvals.
- mode: READ
  concept: C-GL-MEMBERSHIP
  attribute: access_level
  notes: Re-check push permission (must not rely solely on pre-auth check).
- mode: WRITE
  concept: C-GL-REPOSITORY
  attribute: refs
  notes: Branch or tag refs updated to point to new commits.
- mode: CREATE
  concept: C-GL-COMMIT
  attribute: objects
  notes: New git objects (commits, trees, blobs) written to the object store.

trust:
  user_input:
    - "Pack-file content (attacker-controlled; must be decompressed and parsed safely)"
    - "Ref update directives (old SHA, new SHA, ref name)"
  validation_points:
    - "Force-push to protected branches rejected"
    - "Pack-file size limited to prevent resource exhaustion"
    - "Server-side pre-receive and post-receive hooks execute"

key_transformations:
  - type: UPDATE
    description: >
      Repository refs updated; new git objects written to object store;
      post-receive hooks trigger downstream effects (CI pipeline creation, etc.).

pre_invariants:
- INV-GL-GIT-CLIENT-AUTHORIZED
post_invariants:
- INV-GL-REPO-PUSH-COMMITTED

error_responses:
- code: 403
  condition: Force-push to protected branch rejected
  response_body: "You are not allowed to force push code to a protected branch"
- code: 422
  condition: Pre-receive hook rejected the push
  response_body: "GitLab: Pre-receive hook declined"

security_insights:
  red_flags:
    - "Pack-file inflation attack: decompressed pack must have a maximum allowed size"
    - "Ref names must be validated; specially crafted names can affect filesystem paths on some Git implementations"

status: ACTIVE
---
