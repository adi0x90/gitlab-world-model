---
id: I-GL-DEVFILE-RESOLVE-001
name: Fetch and Resolve Devfile Configuration from Repository
status: ACTIVE
from_concept: C-GL-PROJECT
to_concept: C-GL-DEVFILE
action: READ
description: >
  Loads devfile content from repository state selected by user-controlled ref
  and path, then extracts registry URL, parent references, and components for
  downstream validation and provisioning.
entry_points:
- EP-GL-WORKSPACE-API-CREATE
- EP-GL-INTERNAL-DEVFILE-FETCH
data_flow:
- mode: READ
  concept: C-GL-PROJECT
  attribute: repository_path
  notes: Read repository at devfile_ref and devfile_path.
- mode: CREATE
  concept: C-GL-DEVFILE
  attribute: raw_yaml
  notes: Materialize raw devfile YAML for validation chain.
- mode: CREATE
  concept: C-GL-DEVFILE
  attribute: registry_url
  notes: Extracts registry_url, parent_id, components from parsed YAML.
- mode: CREATE
  concept: C-GL-DEVFILE
  attribute: parent_id
  notes: Parent stack identifier to fetch from registry.
key_transformations:
  - type: CREATE
    description: >
      Repository blob parsed into a devfile object with registry_url and
      parent_id extracted; these extracted fields drive all downstream outbound
      requests, making the YAML parse step the trust boundary for external reach.
pre_invariants:
- INV-GL-DEVFILE-SCHEMA-VALID
- INV-GL-DEVFILE-PARSER-CONSISTENCY-ENFORCED
- INV-GL-DEVFILE-SOURCE-BOUND-TO-REPO-REF
post_invariants:
- INV-GL-DEVFILE-REGISTRY-SOURCE-AUTHORIZED
- INV-GL-DEVFILE-SCHEMA-VERSION-ENFORCED
related_interactions:
  - I-GL-REGISTRY-FETCH-001
  - I-GL-VALIDATE-DEVFILE-PRE-FLAT-001
error_responses:
- code: 400
  condition: Devfile blob missing at requested ref/path
  response_body: Devfile could not be loaded from project
  related_invariant: INV-GL-DEVFILE-SOURCE-BOUND-TO-REPO-REF
- code: 400
  condition: Devfile contains invalid schema version or structure
  response_body: 'Invalid devfile: schema validation failed'
  related_invariant: INV-GL-DEVFILE-SCHEMA-VALID
- code: 400
  condition: Devfile contains custom YAML tags (!binary, !include, etc.)
  response_body: 'Invalid devfile: unsupported YAML tags detected'
  related_invariant: INV-GL-DEVFILE-PARSER-CONSISTENCY-ENFORCED
- code: 403
  condition: registry_url not on instance allowlist
  response_body: 'Untrusted devfile registry URL'
  related_invariant: INV-GL-DEVFILE-REGISTRY-SOURCE-AUTHORIZED
- code: 404
  condition: No .devfile.yaml found in repository
  response_body: 'Devfile not found in repository'
- code: 422
  condition: Devfile YAML parse failed
  response_body: Devfile YAML could not be parsed
  related_invariant: INV-GL-DEVFILE-SOURCE-BOUND-TO-REPO-REF
---

## Trust Boundaries

- **Repository Content → Application Logic**: The devfile is user-authored
  content stored in a repository. It must be treated as untrusted input.
  An attacker with Developer-level access to any project can push a malicious
  `.devfile.yaml`.

## Security Notes

A `!binary` YAML tag can create a parser differential: the validator sees one
structure while the runtime parser resolves the tag differently, allowing
`registry_url` to point to an attacker-controlled server.

Key defenses:
1. **YAML tag rejection**: Use a safe YAML loader that does not resolve custom
   tags. Reject any devfile containing `!binary`, `!include`, or other YAML tags.
2. **Schema validation**: Validate against the declared devfile schema version.
   Reject unknown fields.
3. **Registry allowlist**: The `registry_url` MUST be checked against an
   admin-configured allowlist before any outbound request is made.

## Related Artifacts

- **Flow**: F-GL-WORKSPACE-PROVISION (step 1), F-GL-WORKSPACE-CREATE-PIPELINE (step 2), F-GL-DEVFILE-TRUST-BOUNDARY (step 1)
- **Next interaction**: I-GL-REGISTRY-FETCH-001 (archive fetch) or I-GL-VALIDATE-DEVFILE-PRE-FLAT-001 (pre-flatten validation)
- **Scenario**: S-GL-PATH-TRAVERSAL-002
