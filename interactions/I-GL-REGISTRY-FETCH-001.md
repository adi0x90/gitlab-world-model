---
id: I-GL-REGISTRY-FETCH-001
name: Fetch Stack Archive from Devfile Registry
status: ACTIVE
from_concept: C-GL-DEVFILE
to_concept: C-GL-ARCHIVE
action: READ
entry_points:
- EP-GL-WORKSPACE-API-CREATE
data_flow:
- mode: READ
  concept: C-GL-DEVFILE
  attribute: registry_url
  notes: Registry URL extracted from devfile (attacker-controlled).
- mode: READ
  concept: C-GL-DEVFILE
  attribute: parent_id
  notes: Stack identifier to request from registry.
- mode: CREATE
  concept: C-GL-ARCHIVE
  attribute: content
  notes: Tar archive downloaded from registry (attacker-crafted).
key_transformations:
  - type: CREATE
    description: >
      Outbound request to an admin-allowlisted registry URL produces a tar
      archive; the archive content is fully attacker-crafted, making response
      validation (structure, size, content-type) the critical gate before
      the archive is passed to extraction.
pre_invariants:
- INV-GL-DEVFILE-REGISTRY-SOURCE-AUTHORIZED
- INV-GL-REGISTRY-TRANSPORT-TLS-ENFORCED
post_invariants:
- INV-GL-REGISTRY-RESPONSE-STRUCTURE-VALIDATED
- INV-GL-ARCHIVE-SIZE-BOUNDED
related_interactions:
  - I-GL-DEVFILE-RESOLVE-001
  - I-GL-ARCHIVE-EXTRACT-001
error_responses:
- code: 403
  condition: Registry URL not on allowlist
  response_body: 'Registry not trusted'
  related_invariant: INV-GL-DEVFILE-REGISTRY-SOURCE-AUTHORIZED
- code: 502
  condition: Registry unreachable or TLS verification failed
  response_body: 'Failed to contact devfile registry'
  related_invariant: INV-GL-REGISTRY-TRANSPORT-TLS-ENFORCED
- code: 400
  condition: Registry response invalid or archive exceeds size limit
  response_body: 'Invalid registry response'
  related_invariant: INV-GL-REGISTRY-RESPONSE-STRUCTURE-VALIDATED
---

## Trust Boundaries

- **Internal Server → External Registry**: The most dangerous trust boundary
  crossing in the workspace provisioning flow. The `registry_url` originates
  from attacker-controlled devfile content. The registry response (including
  the tar archive) is fully attacker-crafted.

- **SSRF risk**: If `registry_url` is not validated against an allowlist, the
  attacker can force the GitLab server to make requests to internal network
  services (e.g., cloud metadata endpoints at 169.254.169.254).

## Security Notes

An attacker-controlled devfile registry is a trivial HTTP server that can host:

```
/v2index/index.json          → Stack index listing a plausible stack name
/devfiles/nodejs/archive.tar → Malicious tar with path traversal entries
```

Key defenses:
1. **Registry allowlist**: Only contact admin-approved registry URLs. Reject
   all user-specified URLs by default.
2. **TLS enforcement**: Require HTTPS with valid certificates. No HTTP fallback.
3. **Response validation**: Validate content-type, enforce size limits, and
   verify the archive structure before passing to extraction.
4. **SSRF prevention**: Block requests to private IP ranges, link-local
   addresses, and localhost.
5. **Timeout enforcement**: Set strict timeouts on registry fetches to prevent
   slowloris-style DoS.

## Related Artifacts

- **Flow**: F-GL-WORKSPACE-PROVISION (step 3)
- **Previous interaction**: I-GL-DEVFILE-RESOLVE-001
- **Next interaction**: I-GL-ARCHIVE-EXTRACT-001
- **Scenario**: S-GL-PATH-TRAVERSAL-002
