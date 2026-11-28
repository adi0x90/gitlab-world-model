---
id: C-GL-DEVFILE
name: Workspace Configuration File (Devfile)
status: ACTIVE
version: 1.0.0
promise: >
  A Devfile is untrusted workspace configuration input that declares the
  development environment setup — parent stacks, components, and registry
  sources — and must pass strict pre-flatten and post-flatten constraints
  before affecting provisioning, with all referenced external URLs validated
  against a trust policy before the system fetches remote resources.
attributes:
- name: schema_version
  type: string
  description: Devfile schema version (e.g., "2.2.0")
  sensitive: false
- name: parent_id
  type: string
  description: Parent stack identifier referenced from registry (e.g., "nodejs")
  sensitive: false
- name: registry_url
  type: string
  description: URL of the devfile registry to fetch parent stack from
  sensitive: true
- name: components
  type: array
  description: List of workspace components (containers, volumes, endpoints)
  sensitive: false
- name: source_repository_id
  type: string
  description: Repository where this devfile is stored
  sensitive: false
- name: source_commit_sha
  type: string
  description: Commit SHA from which devfile was read
  sensitive: false
- name: source_branch
  type: string
  description: Branch from which devfile was read
  sensitive: false
- name: devfile_ref
  type: string
  description: Git ref (branch/tag/SHA) used to locate the devfile in the repository
  sensitive: false
- name: devfile_path
  type: string
  description: File path within the repository (e.g., ".devfile.yaml")
  sensitive: false
- name: parent
  type: object
  description: Parent inheritance object from devfile YAML (must be validated before flatten)
  sensitive: false
- name: parent_uri
  type: string
  description: URI of the parent devfile reference
  sensitive: false
- name: parent_source_type
  type: enum
  enum_values: [none, project_blob, registry_url, local_file]
  description: Classification of parent reference source for allowlist policy
  sensitive: false
- name: mount_paths
  type: array
  description: Volume mount paths derived from devfile (must be confined to workspace root)
  sensitive: false
- name: raw_yaml
  type: string
  description: Raw devfile YAML content before parsing and validation
  sensitive: false
- name: processed_devfile
  type: object
  description: Parsed, flattened, and validated devfile structure ready for provisioning
  sensitive: false
invariants:
- INV-GL-DEVFILE-SCHEMA-VALID
- INV-GL-DEVFILE-PARSER-CONSISTENCY-ENFORCED
- INV-GL-DEVFILE-REGISTRY-SOURCE-AUTHORIZED
- INV-GL-WS-CONFIG-TRUST
- INV-GL-DEVFILE-SOURCE-BOUND-TO-REPO-REF
- INV-GL-DEVFILE-SCHEMA-VERSION-ENFORCED
- INV-GL-DEVFILE-PARENT-INHERITANCE-BLOCKED
- INV-GL-DEVFILE-FLATTEN-GATED-BY-PRECHECK
- INV-GL-DEVFILE-POST-FLATTEN-CONSTRAINTS-ENFORCED
- INV-GL-DEVFILE-RESERVED-PREFIX-BLOCKED
- INV-GL-DEVFILE-PARENT-SOURCE-ALLOWLIST
- INV-GL-DEVFILE-MOUNT-PATH-CONFINED
- INV-GL-DEVFILE-FETCH-AUTH-CONTEXT-BOUND
- INV-GL-WORKSPACE-CONFIG-BOUNDARY-ENFORCED
entry_points:
- EP-GL-INTERNAL-DEVFILE-FETCH
- EP-GL-INTERNAL-DEVFILE-PREVALIDATE
- EP-GL-INTERNAL-DEVFILE-FLATTEN
- EP-GL-INTERNAL-DEVFILE-POSTVALIDATE
---

## Atomicity

Atomic (a single YAML file parsed once during workspace creation)

## How It Works

A Devfile (`.devfile.yaml`) is a workspace configuration file stored in a project
repository. It follows the Devfile v2 specification and declares how a workspace
should be provisioned: which parent stack to use, what container images to run,
which volume mounts to create, and where to fetch stack definitions from.

During workspace creation, the system reads the devfile from the repository,
parses it as YAML, validates it against the declared schema version, and extracts
the `registry_url` and `parent_id` fields. These fields drive the subsequent
registry fetch that downloads stack archives into the workspace.

The `registry_url` attribute is marked `sensitive: true` because it is
user-authored — anyone with Developer-level access to a project can push a
`.devfile.yaml` with any URL. This URL causes the server to make outbound HTTP
requests to fetch stack definitions. The `parent_id` selects which stack archive
to download from the registry.

YAML parsing of devfiles requires care: the YAML specification supports custom
tags (`!binary`, `!include`, etc.) which can cause the validator and runtime
parser to interpret the same document differently (parser differential). Safe
YAML loading without tag resolution is required.

## Processing Chain

The devfile passes through a strict validation pipeline before it can influence
workspace provisioning:

1. **Fetch** (EP-GL-INTERNAL-DEVFILE-FETCH) — Load raw YAML from repository at ref/path
2. **Pre-validate** (EP-GL-INTERNAL-DEVFILE-PREVALIDATE) — Reject unsupported schema versions and parent inheritance
3. **Flatten** (EP-GL-INTERNAL-DEVFILE-FLATTEN) — Produce normalized devfile, gated by precheck
4. **Post-validate** (EP-GL-INTERNAL-DEVFILE-POSTVALIDATE) — Enforce structural constraints and reserved prefix rules

## Security Investigation Candidates

- "registry_url pointing to untrusted or attacker-controlled server"
- "YAML parser differential exploiting custom tags to bypass validation"
- "Schema version mismatch enabling unexpected fields or behaviors"
- "Parent stack ID typosquatting (registering legitimate-sounding names)"
- "SSRF via registry_url targeting internal network services (169.254.169.254)"
- "Devfile injection via merge request (malicious devfile in feature branch)"
- "Multiple devfiles in repository with precedence confusion"
- "Environment variable interpolation in devfile values leaking secrets"
- "Parent source type allowing unauthorized inheritance (registry bypass)"
- "Mount paths escaping workspace root via traversal in devfile-derived paths"
