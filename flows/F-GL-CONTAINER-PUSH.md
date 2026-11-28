---
id: F-GL-CONTAINER-PUSH
name: Container Image Registry Authentication and Push
actor: C-GL-USER
goal: >
  Allow an authorized user or CI job to authenticate to the GitLab Container
  Registry and push a Docker/OCI image, with the registry JWT scoped to the
  project namespace and operation.
trigger:
  type: user_action
  description: User or CI runner executes `docker push` targeting the GitLab Container Registry.
preconditions:
  - type: invariant
    invariant: INV-GL-USER-AUTHENTICATED
    description: Actor holds valid GitLab credentials (PAT, job token, or deploy token).
steps:
  - order: 1
    actor: C-GL-USER
    interaction: I-GL-CONTAINER-AUTH-001
    purpose: >
      Authenticate to the registry and obtain a short-lived JWT with push scope
      for the target repository namespace.
    pre:
      - INV-GL-USER-AUTHENTICATED
    post:
      - INV-GL-GIT-CLIENT-AUTHORIZED
  - order: 2
    actor: C-GL-USER
    interaction: I-GL-CONTAINER-PUSH-001
    purpose: >
      Upload image layers and manifest to the registry; verify layer digests;
      validate image name against authorized project namespace.
    pre:
      - INV-GL-GIT-CLIENT-AUTHORIZED
    post:
      - INV-GL-CONTAINER-IMAGE-STORED
postconditions:
  - type: invariant
    invariant: INV-GL-CONTAINER-IMAGE-STORED
    description: Image layers and manifest stored in the Container Registry.
status: ACTIVE
---
