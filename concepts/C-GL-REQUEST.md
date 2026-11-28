---
id: C-GL-REQUEST
name: HTTP Request Envelope
status: ACTIVE
version: 1.0.0
archetype: Input/Boundary
promise: A Request represents an untrusted, external input envelope crossing into
  GitLab, carrying attacker-controlled data that MUST be validated, size-bounded,
  and safely routed to downstream concepts (parsers, renderers, business logic).
attributes:
- name: requestId
  type: string
  description: Unique identifier for the request (trace/correlation)
  sensitive: false
- name: method
  type: enum
  description: HTTP method
  sensitive: false
- name: path
  type: string
  description: Request path (may include attacker-chosen parameters)
  sensitive: false
- name: query
  type: object
  description: Parsed query parameters
  sensitive: false
- name: headers
  type: object
  description: Request headers (may contain auth tokens, content types, etc.)
  sensitive: true
- name: contentType
  type: string
  description: Declared content type for body parsing
  sensitive: false
- name: body
  type: string
  description: Request body payload (attacker-controlled)
  sensitive: true
- name: size
  type: integer
  description: Total request size in bytes (headers + body)
  sensitive: false
- name: actorContext
  type: object
  description: Derived authentication/authorization context (user/session/token)
  sensitive: true
entry_points:
- EP-GL-REQUEST-APP-DISPATCH
- EP-GL-REQUEST-EDGE-RECEIVE
---

## Atomicity
Atomic (single request instance)

## States
- name: received
  description: Request accepted by edge / HTTP layer
- name: pending
  description: Request queued for handling
- name: parsing
  description: Request input being parsed/validated
- name: handled
  description: Request handled successfully
- name: rejected
  description: Request rejected by validation/auth/guards
- name: timed_out
  description: Request handling exceeded time budget

## Security Investigation Candidates
- Request body or headers bypass size limits (resource exhaustion)
- Content-Type confusion (parsing as a different format than intended)
- Missing or inconsistent request timeouts across endpoints
- Request smuggling / ambiguous parsing between proxies and app server
- Parameter pollution (multi-value keys) altering authorization logic
- Authentication context derivation errors (token parsing confusion)

## Notes
Request is the primary trust boundary where attacker-controlled bytes enter the system. CVE-2023-6159 is an example where Request.body reached a regex-based parser without sufficient time/resource bounding, enabling a denial-of-service via catastrophic backtracking. This concept is intentionally abstract: it represents the envelope and its security-relevant attributes, not any specific framework class.
