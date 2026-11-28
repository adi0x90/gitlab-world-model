---
id: E-GL-REDOS-CARGO-001-01
title: "Cargo.toml parser timing baseline vs attack candidate on CE 16.8.0"
scenario_ref: S-GL-REDOS-CARGO-001
objective: >
  Detect potential regex-driven denial of service by comparing blob-render timings
  for benign vs high-complexity Cargo.toml payloads.
base_setup:
  description: "Public project with benign Cargo.toml; authenticated viewer requests blob page."
  actor: "viewer user"
base_action:
  steps:
    - order: 1
      description: "GET /-/blob/main/Cargo.toml three times with benign file."
base_expected:
  outcome: "Render completes in bounded time with stable response codes."
  invariants:
    - invariant: INV-GL-PARSE-TIME-BOUNDED
      expected_state: HOLDS
att_setup:
  description: "Same file path updated to high-complexity dependency version string."
  actor: "same viewer user"
att_action:
  steps:
    - order: 1
      description: "PUT updated Cargo.toml containing 50k-character stress string."
    - order: 2
      description: "GET same blob endpoint three times and measure response time."
att_expected:
  outcome: "If vulnerable, attack timings should be materially slower or timeout."
  invariants:
    - invariant: INV-GL-PARSE-TIME-BOUNDED
      expected_state: HOLDS
    - invariant: INV-GL-PARSER-REGEX-SAFE
      expected_state: HOLDS
observations:
  executed_at: "2026-03-02T03:14:38Z"
  environment: "Docker target gitlab/gitlab-ce:16.8.0-ce.0 at http://localhost:8941."
  evidence_files:
    - "/tmp/cve6159_results.json"
    - "/tmp/cve6159_times_benign.tsv"
    - "/tmp/cve6159_times_attack.tsv"
  base_results:
    status_code: 200
    response_body: "Benign run timings observed around ~1.1s to ~2.0s."
  att_results:
    status_code: 200
    response_body: "Attack candidate run timings observed around ~1.0s to ~1.4s."
  delta:
    summary: >
      No measurable slowdown emerged for this payload family on tested blob-render
      path; attack timings were comparable to baseline.
    differences:
      - aspect: "Timing profile"
        baseline: "Average near low single-digit seconds."
        attack: "Average near baseline or slightly lower."
        significance: "No evidence of catastrophic backtracking with this payload."
    invariant_states:
      - invariant: INV-GL-PARSE-TIME-BOUNDED
        state: HOLDS
        evidence: "All requests completed quickly with 200."
      - invariant: INV-GL-PARSER-REGEX-SAFE
        state: INCONCLUSIVE
        evidence: "Only one payload family tested; no trigger found."
verdict:
  result: INCONCLUSIVE
  summary: >
    CVE-2023-6159 was not reproduced with the tested payload on this local CE 16.8.0
    instance. Additional known-bad regex trigger patterns are required.
  confidence: MEDIUM
status: DRAFT
version: "0.1.0"
---
