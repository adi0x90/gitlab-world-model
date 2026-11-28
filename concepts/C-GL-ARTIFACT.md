---
id: C-GL-ARTIFACT
name: CI/CD Job Artifact
status: ACTIVE
version: 1.0.0
archetype: Data/Output
promise: >
  Files produced by a CI/CD job and stored for a configurable retention period.
  Artifacts are scoped to the job's pipeline and project; access must be
  authorized against the project's visibility and the requesting user's role.
attributes:
- name: artifact_id
  type: string
  description: Unique artifact identifier
  sensitive: false
- name: job_id
  type: reference
  description: Job that produced the artifact
  sensitive: false
- name: path
  type: string
  description: File path within the artifact archive (user-defined, traversal risk)
  sensitive: false
- name: size
  type: integer
  description: Artifact file size in bytes
  sensitive: false
- name: artifact_type
  type: enum
  enum_values:
  - archive
  - junit
  - cobertura
  - dotenv
  - lsif
  description: Type of artifact (affects how it is processed and displayed)
  sensitive: false
- name: expires_at
  type: timestamp
  description: Expiry timestamp after which the artifact is deleted
  sensitive: false
invariants:
- INV-GL-USER-AUTHENTICATED
entry_points:
- EP-GL-JOB-API-ARTIFACT-DOWNLOAD
- EP-GL-JOB-API-READ
---
