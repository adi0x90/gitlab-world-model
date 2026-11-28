---
id: C-GL-CONTAINER-IMAGE
name: Container Registry Image
status: ACTIVE
version: 1.0.0
archetype: Data/Artifact
promise: >
  A Docker/OCI container image stored in the GitLab Container Registry.
  Visibility is inherited from the project; push and pull operations require
  authentication. Image names and tags are attacker-supplied and must be
  validated before storage.
attributes:
- name: image_name
  type: string
  description: Full image name including namespace (attacker-controlled)
  sensitive: false
- name: tag
  type: string
  description: Image tag (e.g., latest, v1.0; attacker-controlled)
  sensitive: false
- name: digest
  type: string
  description: Content-addressable digest (sha256:...)
  sensitive: false
- name: size
  type: integer
  description: Total image size in bytes
  sensitive: false
- name: project_id
  type: reference
  description: Project namespace the image belongs to
  sensitive: false
- name: created_at
  type: timestamp
  description: When the image was pushed
  sensitive: false
invariants:
- INV-GL-USER-AUTHENTICATED
entry_points:
- EP-GL-CONTAINER-REGISTRY-AUTH
- EP-GL-CONTAINER-REGISTRY-PUSH
- EP-GL-CONTAINER-REGISTRY-PULL
---
