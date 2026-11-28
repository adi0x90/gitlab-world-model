---
id: S-GL-REDOS-CARGO-001
title: Regular Expression Denial of Service in Cargo.toml Parsing
status: DRAFT
hypothesis: 'Regex parsing operations in Cargo.toml processing may lack timeout protection,
  allowing crafted input patterns to trigger catastrophic backtracking and cause denial
  of service through resource exhaustion.

  '
targeted_invariants:
- INV-GL-PARSE-TIME-BOUNDED
- INV-GL-BLOB-SIZE-LIMITED
- INV-GL-REGEX-NO-CATASTROPHIC-BACKTRACK
attack_vector:
  anchor:
    type: entry_point
    ref: EP-GL-PARSER-BLOB-VIEW
    description: GET /{namespace}/{project}/-/blob/{branch}/Cargo.toml
  manipulation:
    type: fault_injection
    details: 'Craft Cargo.toml content with patterns that trigger exponential regex
      backtracking: version fields with repetitive characters followed by non-matching
      terminator (e.g., "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAB")

      '
expected_outcome:
  if_vulnerable: 'Parse operation takes >30 seconds. HTTP request times out (502/504).
    Server CPU spikes to 100%. Response time is exponential relative to payload length.

    '
  if_secure: 'Parse completes or terminates within timeout (<5-30s). Request returns
    with appropriate error (400/422). Server CPU remains bounded. Other users unaffected.

    '
---

## Targets

- **Concepts**: C-GL-FILE, C-GL-PARSER, C-GL-PROJECT
- **Entry Points**: EP-GL-PARSER-BLOB-VIEW, EP-GL-PARSER-SYNTAX-HIGHLIGHT

## Vulnerable Regex Patterns

| Pattern | Risk |
|---------|------|
| `(a+)+b` | Nested quantifiers |
| `(a\|a)*b` | Alternation ambiguity |
| `(a*)*b` | Nested quantifiers |

## Payload Structure

```toml
[dependencies]
malicious-dep = { version = "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAB" }
```

- Length: 40-100 characters
- Pattern: Repetitive characters with non-matching terminator
- Target: Version validation, package name validation, or URL parsing regex

## Negative Sequence

1. User commits/uploads modified Cargo.toml file
2. GitLab triggers parser to validate and extract dependencies
3. Parser applies regex to version/package name/URL fields
4. **MISSING**: Timeout mechanism or backtracking limit
5. **MISSING**: Input complexity analysis before regex application
6. Regex engine enters catastrophic backtracking
7. Parser consumes excessive CPU (30s - minutes)
8. Request hangs or times out at gateway level
9. Server resources exhausted, affecting other users

## Notes

Similar ReDoS issues may exist in other file parsers (package.json, requirements.txt,
Gemfile). Defense requires timeout mechanisms, non-backtracking regex engines (RE2),
and input complexity analysis.

