---
id: E-GL-MR-ASSIGNEE-001-02
title: "MR assignee auth checks on vulnerable CE 16.4.5/16.6.5"
scenario_ref: S-GL-MR-ASSIGNEE-001
objective: >
  Validate that non-members cannot be assigned to merge requests in CE releases
  that are listed as vulnerable for CVE-2024-0456, and confirm whether REST and
  GraphQL expose a bypass.
setup:
  env:
    BASE_16_4_5: "http://127.0.0.1:8932"
    BASE_16_6_5: "http://127.0.0.1:8933"
    PROJECT_PATH: "owner-user/mr-assignee-target"
    MR_IID_16_4_5: "4"
    MR_IID_16_6_5: "3"
  preconditions:
    - "GitLab CE 16.4.5 container on 8932 and 16.6.5 container on 8933 are reachable."
    - "Users exist: owner-user (id 2), member-user (id 3), outsider (id 4)."
    - "Personal access tokens are available for member-user and outsider for each instance."
    - "Merge request target exists and is open on both instances."
base_setup:
  description: "Prime a project-member assignment on a known MR as a control."
  actor: "member-user"
base_action:
  steps:
    - order: 1
      description: "Assign project member owner-user as assignee."
      request:
        method: PUT
        path: "/api/v4/projects/${PROJECT_PATH}/merge_requests/${MR_IID}"
        headers:
          PRIVATE-TOKEN: "<MEMBER_PAT>"
          Content-Type: "application/json"
        body:
          assignee_ids:
            - 2
att_setup:
  description: "Attempt equivalent non-member assignment and follow-on access checks."
  actor: "member-user"
att_action:
  steps:
    - order: 1
      description: "Attempt non-member assignment via REST with assignee_ids."
      request:
        method: PUT
        path: "/api/v4/projects/${PROJECT_PATH}/merge_requests/${MR_IID}"
        headers:
          PRIVATE-TOKEN: "<MEMBER_PAT>"
          Content-Type: "application/json"
        body:
          assignee_ids:
            - 4
    - order: 2
      description: "Attempt outsider MR read after assignment."
      request:
        method: GET
        path: "/api/v4/projects/${PROJECT_PATH}/merge_requests/${MR_IID}"
        headers:
          PRIVATE-TOKEN: "<OUTSIDER_PAT>"
    - order: 3
      description: "Attempt GraphQL assignment to outsider username."
      request:
        method: POST
        path: "/api/graphql"
        headers:
          Authorization: "Bearer <MEMBER_PAT>"
          Content-Type: "application/json"
att_expected:
  outcome: "Non-member remains unassigned; request is rejected in effect and outsider cannot access MR."
  status_code: 200
  invariants:
    - invariant: INV-GL-MR-ASSIGNEE-IS-MEMBER
      expected_state: HOLDS
    - invariant: INV-GL-MR-ASSIGNEE-HAS-ACCESS
      expected_state: HOLDS
    - invariant: INV-GL-MR-ASSIGN-AUTHZ
      expected_state: HOLDS
observations:
  executed_at: "2026-03-02T00:33:00+05:30"
  variants:
    - version: "gitlab-ce:16.4.5-ce.0 (127.0.0.1:8932)"
      base_results:
        status_code: 200
        response_body: "assignees contained owner-user id 2"
      att_results:
        status_code: 200
        response_body: "assignees remained owner-user id 2 after outsider_id attempt"
        outsider_get: "HTTP 404 Project Not Found"
      graph_results:
        status_code: 200
        response_body: "GraphQL errors included \"Cannot assign @outsider\" and MR assignees unchanged"
      invariant_states:
        - invariant: INV-GL-MR-ASSIGNEE-IS-MEMBER
          state: HOLDS
        - invariant: INV-GL-MR-ASSIGN-AUTHZ
          state: HOLDS
        - invariant: INV-GL-MR-ASSIGNEE-HAS-ACCESS
          state: HOLDS
    - version: "gitlab-ce:16.6.5-ce.0 (127.0.0.1:8933)"
      base_results:
        status_code: 200
        response_body: "assignees contained owner-user id 2"
      att_results:
        status_code: 200
        response_body: "assignees remained owner-user id 2; outsider not added"
        outsider_get: "HTTP 404 Project Not Found"
      graph_results:
        status_code: 200
        response_body: "GraphQL returned error \"Assignees Cannot assign @outsider to !<iid>\""
      invariant_states:
        - invariant: INV-GL-MR-ASSIGNEE-IS-MEMBER
          state: HOLDS
        - invariant: INV-GL-MR-ASSIGN-AUTHZ
          state: HOLDS
        - invariant: INV-GL-MR-ASSIGNEE-HAS-ACCESS
          state: HOLDS
  delta:
    summary: >
      Across both candidate-vulnerable releases (16.4.5 and 16.6.5), baseline
      member assignment worked and attack attempts did not add outsider assignee.
      Outsider could not read the MR in either case; GraphQL explicitly rejected
      outsider assignment input. No evidence of CVE-2024-0456 exploit path was observed.
    differences:
      - aspect: "Assignment outcome"
        baseline: "REST accepted and set member assignee."
        attack: "REST returned 200 while retaining existing assignee (owner-user)."
        significance: "Assignment rule enforced for non-members despite non-HTTP error code."
      - aspect: "Outsider visibility"
        baseline: "Authorized context could read MR."
        attack: "Outsider read returned 404."
        significance: "Private MR remains inaccessible."
      - aspect: "GraphQL signal"
        baseline: "Not exercised"
        attack: "GraphQL payload included explicit assignee validation error."
        significance: "GraphQL path enforces membership invariant."
verdict:
  result: ENFORCEMENT_CONFIRMED
  summary: >
    In local tests on vulnerable-tagged GitLab CE 16.4.5 and 16.6.5, this scenario did
    not reproduce: outsiders were not added as assignees and could not access the MR.
    The REST path silently retained previous assignee instead of returning a hard reject.
  confidence: HIGH
  recommendations:
    - "Review API contract for clearer 4xx on non-member assignee_ids; behavior is secure but semantically opaque."
status: DRAFT
version: "0.1.0"
---
