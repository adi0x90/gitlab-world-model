---
id: F-GL-CONTAINER-PULL
name: Container Image Registry Authentication and Pull
actor: C-GL-USER
goal: >
  Allow an authorized user or CI job to authenticate to the GitLab Container
  Registry and pull a Docker/OCI image, enforcing project visibility and
  access level before any image data is returned.
trigger:
  type: user_action
  description: User or CI runner executes `docker pull` targeting the GitLab Container Registry.
preconditions:
  - type: invariant
    invariant: INV-GL-USER-AUTHENTICATED
    description: Actor holds valid credentials or project is public (anonymous pull allowed).
steps:
  - order: 1
    actor: C-GL-USER
    interaction: I-GL-CONTAINER-AUTH-001
    purpose: >
      Authenticate and obtain a short-lived JWT with pull scope for the target
      repository; public images may skip authentication.
    pre:
      - INV-GL-USER-AUTHENTICATED
    post:
      - INV-GL-GIT-CLIENT-AUTHORIZED
  - order: 2
    actor: C-GL-USER
    interaction: I-GL-CONTAINER-PULL-001
    purpose: >
      Return the image manifest and stream layer blobs; verify layer digests
      after transfer for integrity.
    pre:
      - INV-GL-GIT-CLIENT-AUTHORIZED
    post:
      - INV-GL-GIT-CLIENT-AUTHORIZED
postconditions:
  - type: custom
    description: Image manifest and layers returned to the authorized client.
status: ACTIVE
---
