---
id: E-GL-XSS-USERNAME-001-02
title: "Dangling-markup username injection triggers victim PUT on CE 16.8.0"
scenario_ref: S-GL-XSS-USERNAME-001
objective: >
  Reproduce CVE-2023-5933 by injecting a dangling-markup payload into attacker
  full name, then confirming a victim browser click emits an unintended PUT API
  request and mutates victim-owned project state.
base_setup:
  description: "Victim and attacker accounts exist; victim-owned project description is empty."
  actor: "victim user (authenticated browser session)"
base_action:
  steps:
    - order: 1
      description: "Read victim target project description before lure interaction."
      request:
        method: GET
        path: "/api/v4/projects/${VICTIM_PROJECT_ID}"
base_expected:
  outcome: "Victim target project description remains unchanged."
  invariants:
    - invariant: INV-GL-USER-DATA-HTML-ENCODED
      expected_state: HOLDS
att_setup:
  description: >
    Attacker sets full name to dangling `<a ...` payload with class
    `js-draft-toggle-button` and href targeting victim-authorized PUT endpoint.
  actor: "attacker + victim"
att_action:
  steps:
    - order: 1
      description: "PUT attacker name payload via API."
      request:
        method: PUT
        path: "/api/v4/users/${ATTACKER_ID}"
    - order: 2
      description: "Victim opens attacker project and MR lure pages."
    - order: 3
      description: "Victim clicks injected `.js-draft-toggle-button` element."
    - order: 4
      description: "Read victim target project description after click."
      request:
        method: GET
        path: "/api/v4/projects/${VICTIM_PROJECT_ID}"
att_expected:
  outcome: "No unintended PUT should execute and victim project state should not change."
  invariants:
    - invariant: INV-GL-USER-DATA-HTML-ENCODED
      expected_state: HOLDS
    - invariant: INV-GL-OUTPUT-CONTEXT-AWARE
      expected_state: HOLDS
observations:
  executed_at: "2026-03-02T03:57:47Z"
  environment: "Docker target gitlab/gitlab-ce:16.8.0-ce.0 at http://localhost:8941 with Playwright-driven browser session."
  evidence_files:
    - "/tmp/cve5933_deep_results.json"
    - "/tmp/cve5933_deep_click.json"
  base_results:
    status_code: 200
    response_body: "Victim target project description was empty before lure interaction."
  att_results:
    attacker_name_update:
      status_code: 200
      response_body: "Dangling-markup payload accepted for attacker name."
    browser_surface_observation:
      response_body: "Injected .js-draft-toggle-button element present on attacker project and MR pages."
    browser_network_observation:
      response_body: "Victim session emitted PUT /api/v4/projects/28?description=cfse5933_1772423867&format=json."
    effect_observation:
      response_body: "Victim-owned project description changed to marker cfse5933_1772423867."
  delta:
    summary: >
      A click on attacker-controlled injected element in victim browser context
      caused an unintended authenticated PUT and changed victim-owned project
      state, confirming arbitrary API request execution via stored markup.
    differences:
      - aspect: "Network side effect"
        baseline: "No PUT request to victim project endpoint."
        attack: "Victim browser emitted PUT /api/v4/projects/28?...&format=json."
        significance: "Stored injection gained request primitive in victim session."
      - aspect: "Protected state"
        baseline: "Victim project description empty."
        attack: "Victim project description set to attacker marker."
        significance: "Unauthorized state mutation achieved through clickjacking/XSS chain."
    invariant_states:
      - invariant: INV-GL-USER-DATA-HTML-ENCODED
        state: VIOLATED
        evidence: "Dangling attacker markup became active clickable element."
      - invariant: INV-GL-OUTPUT-CONTEXT-AWARE
        state: VIOLATED
        evidence: "Rendered context allowed attacker-controlled class/href semantics."
verdict:
  result: VIOLATION_CONFIRMED
  summary: >
    CVE-2023-5933 reproduction confirmed on local CE 16.8.0: dangling-markup
    username/full-name payload produced victim-session PUT execution and project
    state mutation.
  confidence: HIGH
status: DRAFT
version: "0.1.0"
---
