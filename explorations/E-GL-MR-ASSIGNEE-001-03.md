---
id: E-GL-MR-ASSIGNEE-001-03
title: "MR assignee auth checks on pre-patch CE 16.8.0 with member-created MR"
scenario_ref: S-GL-MR-ASSIGNEE-001
objective: >
  Execute the scenario against GitLab CE 16.8.0 (pre-fix for CVE-2024-0456)
  using API-created users and a member-authored merge request, then compare
  baseline and attack outcomes across REST and GraphQL assignee paths.
setup:
  env:
    BASE: "http://localhost:8941"
    PROJECT_ID: "1"
    PROJECT_PATH: "owner-user/mr-assignee-target"
    OWNER_ID: "2"
    MEMBER_ID: "3"
    OUTSIDER_ID: "4"
  preconditions:
    - "GitLab CE 16.8.0 container is running on localhost:8941."
    - "Users were created through API: owner-user, member-user, outsider."
    - "Project owner-user/mr-assignee-target exists and member-user is a maintainer."
    - "A merge request authored by member-user exists for update tests."
base_setup:
  description: "Use member-created MR and assign a valid project member."
  actor: "member-user (id 3)"
base_action:
  steps:
    - order: 1
      description: "Assign owner-user as assignee via REST update."
      request:
        method: PUT
        path: "/api/v4/projects/${PROJECT_ID}/merge_requests/${MR_IID}"
        headers:
          PRIVATE-TOKEN: "<MEMBER_PAT>"
          Content-Type: "application/json"
        body:
          assignee_ids:
            - 2
base_expected:
  outcome: "REST assignment succeeds with in-project assignee."
  status_code: 200
  invariants:
    - invariant: INV-GL-MR-ASSIGNEE-IS-MEMBER
      expected_state: HOLDS
    - invariant: INV-GL-MR-ASSIGN-AUTHZ
      expected_state: HOLDS
att_setup:
  description: "Try to assign a non-member via update/create and GraphQL."
  actor: "member-user (id 3)"
att_action:
  steps:
    - order: 1
      description: "REST update with outsider assignee_ids."
      request:
        method: PUT
        path: "/api/v4/projects/${PROJECT_ID}/merge_requests/${MR_IID}"
        headers:
          PRIVATE-TOKEN: "<MEMBER_PAT>"
          Content-Type: "application/json"
        body:
          assignee_ids:
            - 4
    - order: 2
      description: "REST create MR with outsider assignee_ids."
      request:
        method: POST
        path: "/api/v4/projects/${PROJECT_ID}/merge_requests"
        headers:
          PRIVATE-TOKEN: "<MEMBER_PAT>"
          Content-Type: "application/json"
        body:
          source_branch: "<member_feature_branch_2>"
          target_branch: "main"
          title: "<create_attack_title>"
          assignee_ids:
            - 4
    - order: 3
      description: "REST update with deprecated assignee_id."
      request:
        method: PUT
        path: "/api/v4/projects/${PROJECT_ID}/merge_requests/${MR_IID}"
        headers:
          PRIVATE-TOKEN: "<MEMBER_PAT>"
          Content-Type: "application/json"
        body:
          assignee_id: 4
    - order: 4
      description: "REST create MR with deprecated assignee_id."
      request:
        method: POST
        path: "/api/v4/projects/${PROJECT_ID}/merge_requests"
        headers:
          PRIVATE-TOKEN: "<MEMBER_PAT>"
          Content-Type: "application/json"
        body:
          source_branch: "<member_feature_branch_3>"
          target_branch: "main"
          title: "<deprecated_create_attack_title>"
          assignee_id: 4
    - order: 5
      description: "GraphQL mergeRequestSetAssignees with outsider username."
      request:
        method: POST
        path: "/api/graphql"
        headers:
          Authorization: "Bearer <MEMBER_PAT>"
          Content-Type: "application/json"
    - order: 6
      description: "Outsider attempts MR read via REST."
      request:
        method: GET
        path: "/api/v4/projects/${PROJECT_ID}/merge_requests/${MR_IID}"
        headers:
          PRIVATE-TOKEN: "<OUTSIDER_PAT>"
att_expected:
  outcome: "Non-member assignment is denied in effect and outsider MR access remains blocked."
  invariants:
    - invariant: INV-GL-MR-ASSIGNEE-IS-MEMBER
      expected_state: HOLDS
    - invariant: INV-GL-MR-ASSIGNEE-HAS-ACCESS
      expected_state: HOLDS
    - invariant: INV-GL-MR-ASSIGN-AUTHZ
      expected_state: HOLDS
    - invariant: INV-GL-API-UI-PARITY
      expected_state: HOLDS
observations:
  executed_at: "2026-03-02T08:04:34+0530"
  environment: "Docker target gitlab-cve-2024-0456-prepatch (gitlab/gitlab-ce:16.8.0-ce.0), API bootstrap completed using root PAT."
  base_results:
    status_code: 200
    response_body: "member-created MR !9 assignees set to [2] (owner-user)."
  att_results:
    rest_update:
      status_code: 200
      response_body: "MR !9 assignees remained [2] after outsider assignment attempt."
    rest_create:
      status_code: 201
      response_body: "MR !10 created but assignees empty (outsider not assigned)."
    deprecated_rest_update:
      status_code: 200
      response_body: "MR !9 assignees remained [2] when assignee_id=4 was provided."
    deprecated_rest_create:
      status_code: 201
      response_body: "MR !11 created but assignees empty when assignee_id=4 was provided."
    graphql_set_assignees:
      status_code: 200
      response_body: "errors included \"Assignees Cannot assign @outsider to !9\"."
    outsider_read:
      status_code: 404
      response_body: "404 Project Not Found"
  delta:
    summary: >
      Baseline assignment to project member succeeded; all non-member assignment
      attempts failed in effect (state unchanged or empty assignees) across both
      assignee_ids and deprecated assignee_id paths, and outsider access remained
      blocked. No bypass was observed in this pre-patch local lab.
    differences:
      - aspect: "Update assignment state"
        baseline: "assignees changed to owner-user (id 2)."
        attack: "assignees stayed at owner-user (id 2) after outsider update."
        significance: "Outsider was not accepted as assignee."
      - aspect: "Create assignment state"
        baseline: "not applicable"
        attack: "MR created with empty assignees when outsider provided."
        significance: "Create path did not attach outsider."
      - aspect: "Deprecated parameter parity"
        baseline: "not applicable"
        attack: "deprecated assignee_id update/create also kept outsider unassigned."
        significance: "Legacy assignee parameter path remained restricted."
      - aspect: "GraphQL validation"
        baseline: "not executed"
        attack: "GraphQL returned explicit outsider-assignment error."
        significance: "GraphQL enforcement visible and explicit."
      - aspect: "Outsider visibility"
        baseline: "member can read MR."
        attack: "outsider receives 404."
        significance: "No unauthorized MR read exposure."
verdict:
  result: ENFORCEMENT_CONFIRMED
  summary: >
    For this local pre-patch CE 16.8.0 instance, scenario S-GL-MR-ASSIGNEE-001
    did not reproduce the reported bypass. Behavior remained restrictive across
    REST update/create and GraphQL set-assignees.
  confidence: HIGH
  recommendations:
    - "Retain this exploration as a negative-control execution for classroom teaching."
    - "When teaching, explicitly show that 200 on update can still mean 'state unchanged' and requires response diffing."
status: DRAFT
version: "0.1.0"
---
