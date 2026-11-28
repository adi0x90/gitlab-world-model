---
id: E-GL-REDOS-CARGO-001-02
title: "CargoTomlLinker catastrophic regex backtracking micro-repro on CE 16.8.0"
scenario_ref: S-GL-REDOS-CARGO-001
objective: >
  Confirm CVE-2023-6159 by executing the exact CargoTomlLinker regex path with
  benign vs attacker-controlled dependency keys and measuring timeout behavior.
base_setup:
  description: "Run linker with benign dependency key (`serde`) across value-length sweep."
  actor: "test operator via gitlab-rails runner"
base_action:
  steps:
    - order: 1
      description: "Execute CargoTomlLinker.link for key `serde` and value lengths 5,10,15,20,25,30."
base_expected:
  outcome: "Execution remains bounded for benign inputs."
  invariants:
    - invariant: INV-GL-PARSE-TIME-BOUNDED
      expected_state: HOLDS
att_setup:
  description: >
    Use attacker-controlled Cargo key `.*((a|b)+|c)+` (from disclosed repro)
    while keeping the same value-length sweep and 2-second guard.
  actor: "same test operator"
att_action:
  steps:
    - order: 1
      description: "Execute CargoTomlLinker.link with attack key and value lengths 5,10,15,20,25,30."
att_expected:
  outcome: "Execution should remain bounded if regex handling is safe."
  invariants:
    - invariant: INV-GL-PARSE-TIME-BOUNDED
      expected_state: HOLDS
    - invariant: INV-GL-PARSER-REGEX-SAFE
      expected_state: HOLDS
observations:
  executed_at: "2026-03-02T03:59:09Z"
  environment: "Docker target gitlab/gitlab-ce:16.8.0-ce.0; gitlab-rails runner invoking Gitlab::DependencyLinker::CargoTomlLinker."
  evidence_files:
    - "/tmp/cve6159_deep_results.json"
  base_results:
    status_code: 200
    response_body: "Benign key runs stayed ~0.0005s–0.0014s for all tested lengths."
  att_results:
    status_code: 200
    response_body: "Attack key time rose sharply (0.205s at len=20) and hit 2s timeout at len=25 and len=30."
  delta:
    summary: >
      Only attacker-shaped key caused explosive runtime growth and timeout under
      the same value-length sweep where benign key remained stable.
    differences:
      - aspect: "Runtime growth"
        baseline: "Near-constant sub-millisecond timings."
        attack: "Superlinear growth with timeout threshold at value length 25."
        significance: "Catastrophic backtracking behavior reproduced."
      - aspect: "Termination behavior"
        baseline: "All cases complete successfully."
        attack: "Timeouts at higher lengths under 2-second guard."
        significance: "Denial-of-service condition reachable with crafted input."
    invariant_states:
      - invariant: INV-GL-PARSE-TIME-BOUNDED
        state: VIOLATED
        evidence: "Attack key cases reached timeout while benign cases remained bounded."
      - invariant: INV-GL-PARSER-REGEX-SAFE
        state: VIOLATED
        evidence: "Interpolated regex shape exhibits catastrophic backtracking."
verdict:
  result: VIOLATION_CONFIRMED
  summary: >
    CVE-2023-6159 confirmed in local CE 16.8.0 via exact linker-code-path
    micro-repro: attacker key `.*((a|b)+|c)+` drives regex runtime to timeout.
  confidence: HIGH
status: DRAFT
version: "0.1.0"
---
