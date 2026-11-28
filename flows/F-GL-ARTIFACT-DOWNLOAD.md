---
id: F-GL-ARTIFACT-DOWNLOAD
name: CI/CD Artifact Authorization and Download
actor: C-GL-USER
goal: >
  Allow an authorized user to download a CI/CD job artifact, with access
  authorization enforced against project visibility and the requesting user's
  role before any file bytes are returned.
trigger:
  type: user_action
  description: User or CI consumer requests a job artifact download link or stream.
preconditions:
  - type: invariant
    invariant: INV-GL-REPO-READ-AUTHZ
    description: Actor has at least the minimum access level for artifact download.
steps:
  - order: 1
    actor: C-GL-USER
    interaction: I-GL-ARTIFACT-AUTHZ-001
    purpose: >
      Verify the requester has read access to the pipeline's project and that
      the artifact belongs to the specified job within that project (IDOR check).
    pre:
      - INV-GL-REPO-READ-AUTHZ
    post:
      - INV-GL-ARTIFACT-ACCESS-AUTHORIZED
  - order: 2
    actor: C-GL-USER
    interaction: I-GL-ARTIFACT-DOWNLOAD-001
    purpose: >
      Stream the artifact archive to the client with Content-Disposition: attachment
      enforced; path within archive canonicalized to prevent traversal.
    pre:
      - INV-GL-ARTIFACT-ACCESS-AUTHORIZED
    post:
      - INV-GL-ARTIFACT-ACCESS-AUTHORIZED
postconditions:
  - type: invariant
    invariant: INV-GL-ARTIFACT-ACCESS-AUTHORIZED
    description: Artifact served only to authorized requesters.
  - type: custom
    description: Content-Disposition header forces download; prevents inline HTML rendering as XSS vector.
status: ACTIVE
---
