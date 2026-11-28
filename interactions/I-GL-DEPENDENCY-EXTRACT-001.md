---
id: I-GL-DEPENDENCY-EXTRACT-001
name: Parser Extracts Dependencies from Manifest
from_concept: C-GL-PARSER
to_concept: C-GL-FILE
action: READ
description: >
  The parser extracts dependency information from package manifest files
  (Cargo.toml, package.json, requirements.txt, etc.) using format-specific
  parsing logic. This operation processes untrusted content and must be
  protected against algorithmic complexity attacks.
entry_points:
- EP-GL-PARSER-API-PARSE
- EP-GL-FILE-API-READ
data_flow:
- mode: READ
  concept: C-GL-FILE
  attribute: manifest_content
  notes: Raw manifest file content. Untrusted — attacker-authored repository file.
- mode: READ
  concept: C-GL-FILE
  attribute: file_extension
  notes: Determines manifest type (cargo_toml, package_json, gemfile, requirements_txt, go_mod).
- mode: READ
  concept: C-GL-FILE
  attribute: file_size
  notes: Pre-check against parser size limit before parsing.
- mode: CREATE
  concept: C-GL-FILE
  attribute: dependencies
  notes: Structured dependency list extracted from manifest.
trust:
  user_input:
    - "manifest_content from repository file (attacker-authored)"
  validation_points:
    - "Manifest type validation (supported format check)"
    - "File size limit pre-check"
    - "Per-operation timeout on parsing"
    - "Backtracking limit on regex engine for version parsing"
key_transformations:
  - type: CREATE
    description: >
      Raw manifest file content parsed into a structured dependency list using
      format-specific logic; the version specifier parsing step is the
      resource-sensitive gate that must execute within enforced complexity bounds.
pre_invariants:
- INV-GL-PARSER-SIZE-LIMIT
- INV-GL-PARSER-TIMEOUT-SET
- INV-GL-PARSER-TYPE-SUPPORTED
post_invariants:
- INV-GL-PARSER-TIMEOUT
- INV-GL-PARSER-REGEX-SAFE
- INV-GL-DEPENDENCY-VALID
error_responses:
- code: 408
  condition: Dependency extraction exceeds timeout
  response_body: "Dependency extraction timed out"
  related_invariant: INV-GL-PARSER-TIMEOUT
- code: 422
  condition: Manifest syntax is invalid
  response_body: "Invalid manifest format"
- code: 422
  condition: Dependency count exceeds limit
  response_body: "Too many dependencies in manifest"
security_insights:
  red_flags:
    - "Version parsing step uses regex vulnerable to catastrophic backtracking"
    - "Any user with push access to a project can trigger via malformed manifest"
  assumptions:
    - "Per-regex timeouts are enforced at the process level"
    - "Non-backtracking regex engine (RE2) is used where available"
status: ACTIVE
---

## Security Notes

The version parsing step uses regex patterns that can exhibit catastrophic
backtracking. For Cargo.toml, a vulnerable pattern matching version specifiers
like `"1.0.0"` can backtrack exponentially on malformed input like
`"AAAAAAAAAAAAB"`. Mitigations: use non-backtracking regex engines (RE2),
implement per-regex timeouts, add input validation before regex application,
use possessive quantifiers where supported.
