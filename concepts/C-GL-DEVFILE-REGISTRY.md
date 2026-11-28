---
id: C-GL-DEVFILE-REGISTRY
name: Devfile Stack Registry
status: ACTIVE
version: 1.0.0
promise: >
  A Devfile Registry is an external configuration source that serves stack
  definitions and archive artifacts for workspace provisioning, and must be
  explicitly allowlisted and identity-scoped before any referenced content is
  used, with all served artifacts validated before extraction.
attributes:
- name: registry_url
  type: string
  description: Base URL of the registry
  sensitive: true
- name: trust_level
  type: enum
  enum_values:
  - official
  - allowlisted
  - user_specified
  - unknown
  description: Trust classification of this registry source
  sensitive: false
- name: stacks
  type: array
  description: Stack definitions served by this registry (index.json)
  sensitive: false
- name: tls_verified
  type: boolean
  description: Whether TLS certificate was validated on fetch
  sensitive: false
- name: response_size
  type: integer
  description: Size of the registry response in bytes
  sensitive: false
- name: is_allowlisted
  type: boolean
  description: Whether this registry URL is on the instance allowlist
  sensitive: false
- name: auth_context
  type: string
  description: Authorization context used when fetching from this registry
  sensitive: true
invariants:
- INV-GL-DEVFILE-REGISTRY-SOURCE-AUTHORIZED
- INV-GL-REGISTRY-TRANSPORT-TLS-ENFORCED
- INV-GL-REGISTRY-RESPONSE-STRUCTURE-VALIDATED
- INV-GL-DEVFILE-PARENT-SOURCE-ALLOWLIST
- INV-GL-DEVFILE-FETCH-AUTH-CONTEXT-BOUND
entry_points:
- EP-GL-INTERNAL-DEVFILE-FETCH
- EP-GL-INTERNAL-DEVFILE-FLATTEN
---

## Atomicity

Composite (contains an index of stacks and associated archive artifacts)

## How It Works

A Devfile Registry is an external HTTP service that hosts stack definitions and
their associated archive artifacts. It serves a structured index
(`/v2index/index.json`) listing available stacks, and for each stack provides
downloadable archive files containing the stack's filesystem contents.

During workspace provisioning, the system contacts the registry URL specified in
the devfile, fetches the index to locate the requested stack, then downloads the
stack's archive. The registry is an external service whose responses cross a
trust boundary — they must be treated as untrusted input.

The `trust_level` attribute classifies registry sources:

- **official**: GitLab's own registry (e.g., registry.devfile.io)
- **allowlisted**: Admin-approved registries configured at the instance level
- **user_specified**: Registry URL provided in a devfile (untrusted by default)
- **unknown**: Registry URL that doesn't match any known source

The `registry_url` originates from the devfile's `registry_url` attribute, which
is authored by repository contributors. The registry URL determines where the
server sends outbound HTTP requests, making registry trust validation a critical
control point.

## Security Investigation Candidates

- "User-specified registry URL bypassing instance allowlist"
- "Registry serving malicious archive content during stack fetch"
- "Registry MITM if TLS not enforced or certificate not validated"
- "Registry response size/timeout causing denial of service"
- "Stack ID typosquatting (registering known stack names on custom registries)"
- "Registry index poisoning via HTTP cache manipulation"
- "DNS rebinding attack to bypass allowlist check"
- "Registry serving different content on repeated fetches (TOCTOU)"
- "Redirect chain from allowlisted URL to unauthorized destination"
