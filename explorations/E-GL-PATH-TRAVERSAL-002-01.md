---
id: E-GL-PATH-TRAVERSAL-002-01
title: "Workspace traversal scenario execution feasibility probe on CE 16.8.0"
scenario_ref: S-GL-PATH-TRAVERSAL-002
objective: >
  Determine whether the local lab environment exposes the required workspace API
  surface needed to execute CVE-2024-0402 supply-chain traversal scenario.
base_setup:
  description: "Probe instance capabilities and version metadata."
  actor: "test operator (root PAT)"
base_action:
  steps:
    - order: 1
      description: "GET /api/v4/version."
base_expected:
  outcome: "Version endpoint returns instance metadata."
att_setup:
  description: "Probe workspace API surface required by scenario anchor."
  actor: "same test operator"
att_action:
  steps:
    - order: 1
      description: "GET /api/v4/workspaces."
att_expected:
  outcome: "Endpoint should exist in a workspace-capable deployment."
  invariants:
    - invariant: INV-GL-WORKSPACE-BOUNDARY
      expected_state: HOLDS
observations:
  executed_at: "2026-03-02T03:12:28Z"
  environment: "Docker target gitlab/gitlab-ce:16.8.0-ce.0 at http://localhost:8941."
  evidence_files:
    - "/tmp/cve0402_results.json"
  base_results:
    status_code: 200
    response_body: "Version endpoint returned 16.8.0 with enterprise=false."
  att_results:
    status_code: 404
    response_body: "{\"error\":\"404 Not Found\"} on /api/v4/workspaces."
  delta:
    summary: >
      Scenario anchor surface is absent in this CE environment, so the traversal
      exploitation chain cannot be executed here.
    differences:
      - aspect: "Feature surface availability"
        baseline: "Instance reachable and versioned."
        attack: "Workspace API endpoint unavailable."
        significance: "Execution blocked before attack chain begins."
verdict:
  result: INCONCLUSIVE
  summary: >
    CVE-2024-0402 reproduction is blocked in this environment because the required
    Workspaces API surface is unavailable (CE deployment).
  confidence: HIGH
status: DRAFT
version: "0.1.0"
---
