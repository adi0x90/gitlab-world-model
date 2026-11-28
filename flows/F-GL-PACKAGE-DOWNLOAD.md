---
id: F-GL-PACKAGE-DOWNLOAD
name: Package Registry Download with Existence Validation
actor: C-GL-USER
goal: >
  Allow an authorized consumer to download a published package from the GitLab
  Package Registry, with the requested name and version validated for existence
  before the file is streamed.
trigger:
  type: user_action
  description: Developer or CI job runs a format-specific install command (npm install, etc.).
preconditions:
  - type: invariant
    invariant: INV-GL-REPO-READ-AUTHZ
    description: Actor has at least read access to the project (or project is public).
steps:
  - order: 1
    actor: C-GL-USER
    interaction: I-GL-PACKAGE-VALIDATE-001
    purpose: >
      Validate the requested package name and version format for correctness and
      confirm the package exists in the project namespace.
    pre:
      - INV-GL-REPO-READ-AUTHZ
    post:
      - INV-GL-PACKAGE-METADATA-VALID
  - order: 2
    actor: C-GL-USER
    interaction: I-GL-PACKAGE-DOWNLOAD-001
    purpose: >
      Stream the package file to the client or issue a redirect to a pre-signed
      object storage URL; access control re-applied before redirect.
    pre:
      - INV-GL-REPO-READ-AUTHZ
      - INV-GL-PACKAGE-METADATA-VALID
    post:
      - INV-GL-REPO-READ-AUTHZ
postconditions:
  - type: custom
    description: Package file returned to authorized consumer.
status: ACTIVE
---
