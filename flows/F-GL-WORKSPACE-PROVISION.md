---
id: F-GL-WORKSPACE-PROVISION
name: Workspace Provisioning via Devfile Registry
status: ACTIVE
version: 1.0.0
description: >
  Provisions a workspace by resolving a devfile from the project repository,
  fetching the stack archive from the specified devfile registry, and extracting
  the archive into the workspace directory. This is the core supply chain flow
  for workspace content delivery.

actor: C-GL-USER
goal: >
  Provision a workspace with stack content from a devfile registry so that the
  developer has a ready-to-use development environment.

trigger:
  type: user_action
  description: "User requests workspace creation for a project"

scope: >
  From devfile resolution through archive extraction into workspace directory.
  Excludes workspace container orchestration, IDE session setup, and runtime
  isolation beyond filesystem boundaries.

preconditions:
  - type: invariant
    invariant: INV-GL-USER-AUTHENTICATED
    description: "User must be authenticated"
  - type: attribute
    concept: C-GL-REPOSITORY
    attribute: contains_devfile
    description: "Project repository must contain a .devfile.yaml"
  - type: state
    concept: C-GL-WORKSPACE
    state: CREATING
    description: "Workspace has been initialized and is in creating state"

steps:
  - order: 1
    actor: C-GL-PROJECT
    interaction: I-GL-DEVFILE-RESOLVE-001
    purpose: "Parse devfile from project repository to extract registry URL and stack identifier"
    pre:
      - INV-GL-DEVFILE-SCHEMA-VALID
      - INV-GL-DEVFILE-PARSER-CONSISTENCY-ENFORCED
    post:
      - INV-GL-DEVFILE-REGISTRY-SOURCE-AUTHORIZED
    on_failure: abort
    notes: "Devfile content is user-authored. The registry_url and parent_id extracted here determine where step 2 sends outbound requests."

  - order: 2
    actor: C-GL-DEVFILE-PROCESSOR
    interaction: I-GL-REGISTRY-FETCH-001
    purpose: "Download stack archive from the devfile registry"
    pre:
      - INV-GL-DEVFILE-REGISTRY-SOURCE-AUTHORIZED
      - INV-GL-REGISTRY-TRANSPORT-TLS-ENFORCED
    post:
      - INV-GL-REGISTRY-RESPONSE-STRUCTURE-VALIDATED
      - INV-GL-ARCHIVE-SIZE-BOUNDED
    on_failure: abort
    notes: "Registry URL was validated in step 1. This step crosses the Internal-to-External trust boundary — the registry response is fully external input."

  - order: 3
    actor: C-GL-WORKSPACE-PROVISIONER
    interaction: I-GL-ARCHIVE-EXTRACT-001
    purpose: "Extract stack archive contents into workspace directory"
    pre:
      - INV-GL-ARCHIVE-ENTRY-BOUNDARY-ENFORCED
      - INV-GL-PATH-TRAVERSAL-SEQUENCES-REJECTED
      - INV-GL-PATH-CANONICAL
    post:
      - INV-GL-ARCHIVE-EXTRACTION-BOUNDARY-ENFORCED
      - INV-GL-WORKSPACE-BOUNDARY
      - INV-GL-FILE-WITHIN-WORKSPACE
    on_failure: abort
    notes: "Archive entry paths are external input. Each entry must be validated against the workspace boundary before extraction."

postconditions:
  - type: state
    concept: C-GL-WORKSPACE
    state: PROVISIONED
    description: "Workspace directory contains extracted stack files"
  - type: invariant
    invariant: INV-GL-WORKSPACE-BOUNDARY
    description: "All extracted files are within workspace root directory"
  - type: invariant
    invariant: INV-GL-ARCHIVE-EXTRACTION-BOUNDARY-ENFORCED
    description: "No archive entry escaped the extraction boundary"

related:
  concepts:
    - C-GL-USER
    - C-GL-WORKSPACE
    - C-GL-PROJECT
    - C-GL-REPOSITORY
    - C-GL-DEVFILE
    - C-GL-DEVFILE-REGISTRY
    - C-GL-ARCHIVE
    - C-GL-FILE
  interactions:
    - I-GL-DEVFILE-RESOLVE-001
    - I-GL-REGISTRY-FETCH-001
    - I-GL-ARCHIVE-EXTRACT-001
  scenarios:
    - S-GL-PATH-TRAVERSAL-002

security_insights:
  trust_boundaries:
    - "Step 1: Repository Content (user-authored) enters application logic"
    - "Step 2: Internal server contacts external registry (outbound request)"
    - "Step 3: Untrusted archive content written to host filesystem"
  identity_continuity: >
    The user who triggers workspace creation must have Developer+ access to the
    project repository. The system performs steps 1-3 with server-level privileges.
  race_conditions:
    - "Concurrent workspace creation for same project may fetch registry simultaneously"
    - "Devfile content could change between validation and fetch if not pinned to commit"
---

## Trust Boundary Chain

This flow crosses three trust boundaries in sequence:

1. **Repository → Application** (Step 1): User-authored devfile enters the parsing pipeline
2. **Internal → External** (Step 2): Server makes outbound HTTP request to registry URL from devfile
3. **Archive → Filesystem** (Step 3): Untrusted archive entries are written to the host filesystem

Each boundary crossing requires its own invariant enforcement. The security of the entire
flow depends on ALL boundaries being guarded — a single missing check allows the full chain
to be exploited (see S-GL-PATH-TRAVERSAL-002 for a modeled attack scenario).

## Invariant Enforcement Order

For this flow to be secure, invariants must be enforced at each step:

| Step | Invariant | Layer | Purpose |
|------|-----------|-------|---------|
| 1a | INV-GL-DEVFILE-PARSER-CONSISTENCY-ENFORCED | Input Validation | Consistent YAML parsing |
| 1b | INV-GL-DEVFILE-SCHEMA-VALID | Input Validation | Schema conformance |
| 1c | INV-GL-DEVFILE-REGISTRY-SOURCE-AUTHORIZED | Authorization | Registry URL on allowlist |
| 2a | INV-GL-REGISTRY-TRANSPORT-TLS-ENFORCED | Transport | Encrypted registry connection |
| 2b | INV-GL-REGISTRY-RESPONSE-STRUCTURE-VALIDATED | Processing | Well-formed response |
| 2c | INV-GL-ARCHIVE-SIZE-BOUNDED | Resource Limits | Archive size within bounds |
| 3a | INV-GL-ARCHIVE-ENTRY-BOUNDARY-ENFORCED | Input Validation | No traversal in entry names |
| 3b | INV-GL-PATH-CANONICAL | Processing | Paths canonicalized before check |
| 3c | INV-GL-ARCHIVE-EXTRACTION-BOUNDARY-ENFORCED | Authorization | All files within workspace root |
| 3d | INV-GL-WORKSPACE-BOUNDARY | Authorization | Final boundary assertion |
