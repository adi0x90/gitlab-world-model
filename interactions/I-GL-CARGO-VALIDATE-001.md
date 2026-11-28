---
id: I-GL-CARGO-VALIDATE-001
name: Parser Validates Cargo.toml Syntax
from_concept: C-GL-PARSER
to_concept: C-GL-FILE
action: READ
description: >
  The parser validates Cargo.toml file syntax and structure, checking TOML format
  compliance and Cargo-specific schema requirements. This validation triggers
  regex-based parsing that can be exploited for denial of service.
entry_points:
- EP-GL-PARSER-API-VALIDATE
- EP-GL-VIEWER-WEB-RENDER
- EP-GL-FILE-API-CREATE
data_flow:
- mode: READ
  concept: C-GL-FILE
  attribute: toml_content
  notes: Raw Cargo.toml content. Untrusted — attacker-authored repository file.
- mode: READ
  concept: C-GL-FILE
  attribute: file_size
  notes: Pre-check file size against parser limit before parsing.
- mode: CREATE
  concept: C-GL-FILE
  attribute: parsed_manifest
  notes: Structured parse result cached if valid.
trust:
  user_input:
    - "toml_content from repository file (attacker-authored)"
  validation_points:
    - "File size pre-check before parsing"
    - "Per-operation timeout on regex execution"
    - "Backtracking limit on regex engine"
key_transformations:
  - type: CREATE
    description: >
      Raw Cargo.toml content parsed into a structured manifest representation;
      regex-based version specifier parsing is the resource-sensitive step
      that must execute within enforced backtracking and timeout limits.
pre_invariants:
- INV-GL-PARSER-SIZE-LIMIT
- INV-GL-PARSER-TIMEOUT-SET
- INV-GL-PARSER-BACKTRACK-LIMIT
post_invariants:
- INV-GL-PARSER-TIMEOUT
- INV-GL-PARSER-REGEX-SAFE
- INV-GL-PARSER-RESOURCE-BOUND
error_responses:
- code: 408
  condition: Validation exceeds timeout limit
  response_body: "Cargo.toml validation timed out"
  related_invariant: INV-GL-PARSER-TIMEOUT
- code: 422
  condition: TOML syntax errors
  response_body: "Invalid TOML syntax at line {n}"
- code: 422
  condition: Missing required Cargo.toml fields (name, version)
  response_body: "Missing required field: {field}"
- code: 422
  condition: Regex backtracking limit exceeded on version specifier
  response_body: "Version specifier too complex"
  related_invariant: INV-GL-PARSER-REGEX-SAFE
security_insights:
  red_flags:
    - "Version requirement parser uses regex vulnerable to catastrophic backtracking"
    - "Input is attacker-authored repository content — any user with push access can trigger"
  assumptions:
    - "Per-operation timeout is enforced at the process level, not just advisory"
    - "Backtracking limit is set on the regex engine, not just the overall timeout"
status: ACTIVE
---

## Security Notes

The version requirement parser used a regex pattern like `^"?([^"]*)"?$` to
extract version strings. With input like `[x]="` followed by many spaces and
then a non-quote character, the regex engine backtracks exponentially. The fix
requires: (1) using a non-backtracking regex engine or possessive quantifiers,
(2) implementing per-operation timeouts that kill the regex execution, (3) input
sanitization to reject obviously malicious patterns before regex application.
