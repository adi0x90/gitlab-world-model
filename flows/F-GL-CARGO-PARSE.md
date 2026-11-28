---
id: F-GL-CARGO-PARSE
name: Cargo Manifest Parse and Dependency Extraction
actor: C-GL-BLOB-VIEWER
goal: >
  Parse a Cargo.toml manifest file within enforced resource bounds and
  extract a structured dependency list for display or analysis.
trigger:
  type: user_action
  description: Viewer requests blob view or dependency graph for a Cargo.toml file.
preconditions:
  - type: invariant
    invariant: INV-GL-PARSER-SIZE-LIMIT
    description: File size must be within the parser's pre-check limit before parsing begins.
  - type: invariant
    invariant: INV-GL-PARSER-TIMEOUT-SET
    description: Per-operation timeout must be configured before any parsing step executes.
steps:
  - order: 1
    actor: C-GL-BLOB-VIEWER
    interaction: I-GL-FILE-PARSE-001
    purpose: >
      Parse raw file content into a structured AST within enforced size and
      time bounds; reject before parsing if the file exceeds the size limit.
    pre:
      - INV-GL-PARSER-SIZE-LIMIT
      - INV-GL-PARSER-TIMEOUT-SET
    post:
      - INV-GL-PARSER-TIMEOUT
      - INV-GL-PARSER-RESOURCE-BOUND
  - order: 2
    actor: C-GL-PARSER
    interaction: I-GL-CARGO-VALIDATE-001
    purpose: >
      Validate Cargo.toml TOML syntax and schema; the regex-based version
      specifier parser is the resource-sensitive gate and must execute within
      backtracking limits.
    pre:
      - INV-GL-PARSER-SIZE-LIMIT
      - INV-GL-PARSER-TIMEOUT-SET
      - INV-GL-PARSER-BACKTRACK-LIMIT
    post:
      - INV-GL-PARSER-TIMEOUT
      - INV-GL-PARSER-REGEX-SAFE
  - order: 3
    actor: C-GL-PARSER
    interaction: I-GL-DEPENDENCY-EXTRACT-001
    purpose: >
      Extract the structured dependency list from the validated manifest;
      version specifier parsing applies the same backtracking limits as step 2.
    pre:
      - INV-GL-PARSER-TYPE-SUPPORTED
      - INV-GL-PARSER-TIMEOUT-SET
    post:
      - INV-GL-PARSER-TIMEOUT
      - INV-GL-PARSER-REGEX-SAFE
      - INV-GL-DEPENDENCY-VALID
postconditions:
  - type: invariant
    invariant: INV-GL-DEPENDENCY-VALID
    description: Extracted dependency list is structurally valid and within count bounds.
  - type: invariant
    invariant: INV-GL-PARSER-RESOURCE-BOUND
    description: All parsing steps completed within enforced CPU, memory, and time limits.
status: ACTIVE
---

## Security Notes

The resource-exhaustion attack surface in this flow is the regex-based version
specifier parsing in steps 2 and 3. An attacker with push access can craft a
Cargo.toml with version strings that trigger catastrophic backtracking. The key
enforcement points are: (1) size pre-check before step 1, (2) per-operation
timeout enforced at the process level (not just HTTP request level), (3)
backtracking limit on the regex engine for version parsing. All three must be
in place — a missing check at any step allows the attack.

## Related Artifacts

- **Scenario**: S-GL-REDOS-CARGO-001
