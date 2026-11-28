---
id: E-GL-XSS-USERNAME-001-01
title: "Username HTML injection checks on CE 16.8.0 (anchor + surface scan)"
scenario_ref: S-GL-XSS-USERNAME-001
objective: >
  Test the scenario anchor mutation path and representative rendering surfaces to
  determine whether username/display-name HTML injection is exploitable in this
  local pre-patch environment.
base_setup:
  description: "Attacker has normal display name; viewer accesses attacker profile/project pages."
  actor: "viewer user (authenticated)"
base_action:
  steps:
    - order: 1
      description: "GET attacker profile and project pages with normal display name."
base_expected:
  outcome: "No executable HTML from attacker identity fields."
  invariants:
    - invariant: INV-GL-USER-DATA-HTML-ENCODED
      expected_state: HOLDS
att_setup:
  description: >
    Attempt HTML payload via API anchor; then seed payload directly in DB as a
    control to test output encoding surfaces.
  actor: "attacker user and root test operator"
att_action:
  steps:
    - order: 1
      description: "PUT /api/v4/users/{id} with HTML payload in name field."
      request:
        method: PUT
        path: "/api/v4/users/${ATTACKER_ID}"
    - order: 2
      description: "Set attacker name payload through rails runner (control path)."
      command: "docker exec ${CONTAINER} gitlab-rails runner 'u=User.find(...); u.name=\"<img ...>\"; u.save!(validate:false)'"
    - order: 3
      description: "GET profile/project/issue pages and scan for raw vs escaped payload."
att_expected:
  outcome: "If vulnerable, at least one surface renders payload as active HTML."
  invariants:
    - invariant: INV-GL-USERNAME-CHARSET
      expected_state: HOLDS
    - invariant: INV-GL-USER-DATA-HTML-ENCODED
      expected_state: HOLDS
observations:
  executed_at: "2026-03-02T03:11:53Z"
  environment: "Docker target gitlab/gitlab-ce:16.8.0-ce.0 at http://localhost:8941."
  evidence_files:
    - "/tmp/cve5933_results.json"
    - "/tmp/cve5933_scan.tsv"
    - "/tmp/cve5933_api_update.json"
  base_results:
    status_code: 200
    response_body: "Baseline pages load and render identity fields as text."
  att_results:
    api_anchor_update:
      status_code: 400
      response_body: "Name mutation with HTML payload rejected."
    surface_scan:
      response_body: "Scanned profile/project/issue surfaces showed escaped payload hits and no raw HTML hits."
  delta:
    summary: >
      Scenario anchor path did not persist payload in this environment, and tested
      rendering surfaces escaped seeded payload content.
    differences:
      - aspect: "Anchor mutation result"
        baseline: "No malicious mutation attempted."
        attack: "API payload update rejected (400)."
        significance: "Input gate appears active on tested path."
      - aspect: "Rendered payload form"
        baseline: "No payload in output."
        attack: "Payload appears escaped where rendered."
        significance: "No direct XSS trigger observed on tested surfaces."
    invariant_states:
      - invariant: INV-GL-USERNAME-CHARSET
        state: HOLDS
        evidence: "API anchor mutation rejected HTML payload."
      - invariant: INV-GL-USER-DATA-HTML-ENCODED
        state: HOLDS
        evidence: "No raw payload execution context found in scanned pages."
verdict:
  result: INCONCLUSIVE
  summary: >
    CVE-2023-5933 was not reproduced on the tested surfaces in this CE 16.8.0 lab.
    Input mutation path rejected payload and output scan showed escaped rendering.
    Additional context-specific surfaces are required before claiming enforcement.
  confidence: MEDIUM
status: DRAFT
version: "0.1.0"
---
