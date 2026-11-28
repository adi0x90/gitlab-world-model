---
id: C-GL-PACKAGE
name: Package Registry Package
status: ACTIVE
version: 1.0.0
archetype: Data/Artifact
promise: >
  A versioned software package (npm, Maven, PyPI, Go module, Conan, etc.)
  stored in the GitLab Package Registry. Package names, versions, and metadata
  are attacker-supplied and must be validated for format correctness and
  namespace collision before storage.
attributes:
- name: package_id
  type: string
  description: Unique package identifier
  sensitive: false
- name: name
  type: string
  description: Package name (format per registry type; attacker-controlled)
  sensitive: false
- name: version
  type: string
  description: Package version string (attacker-controlled)
  sensitive: false
- name: package_type
  type: enum
  enum_values:
  - npm
  - maven
  - pypi
  - go
  - conan
  - nuget
  - rubygems
  description: Package registry format
  sensitive: false
- name: project_id
  type: reference
  description: Project that owns the package
  sensitive: false
- name: size
  type: integer
  description: Package file size in bytes
  sensitive: false
invariants:
- INV-GL-USER-AUTHENTICATED
entry_points:
- EP-GL-PACKAGE-API-PUBLISH
- EP-GL-PACKAGE-API-DOWNLOAD
---
