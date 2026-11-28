---
id: F-GL-PACKAGE-PUBLISH
name: Package Registry Publication with Metadata Validation
actor: C-GL-USER
goal: >
  Allow an authorized developer to publish a software package to the GitLab
  Package Registry, with package name, version, and file validation enforced
  before storage.
trigger:
  type: user_action
  description: Developer runs a format-specific publish command (npm publish, mvn deploy, etc.).
preconditions:
  - type: invariant
    invariant: INV-GL-USER-AUTHENTICATED
    description: Actor holds a valid token (PAT or job token) with write access to the project.
steps:
  - order: 1
    actor: C-GL-USER
    interaction: I-GL-PACKAGE-VALIDATE-001
    purpose: >
      Validate package name and version format against the registry type's rules;
      verify version uniqueness within the project namespace and that file size
      is within configured limits.
    pre:
      - INV-GL-USER-AUTHENTICATED
    post:
      - INV-GL-PACKAGE-METADATA-VALID
  - order: 2
    actor: C-GL-USER
    interaction: I-GL-PACKAGE-PUBLISH-001
    purpose: >
      Store the package file in object storage and create the metadata record;
      the package is immediately available for download.
    pre:
      - INV-GL-USER-AUTHENTICATED
      - INV-GL-PACKAGE-METADATA-VALID
    post:
      - INV-GL-PACKAGE-PUBLISHED
postconditions:
  - type: invariant
    invariant: INV-GL-PACKAGE-PUBLISHED
    description: Package stored and available for authorized consumers.
status: ACTIVE
---
