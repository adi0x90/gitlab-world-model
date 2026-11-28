---
id: E-GL-MR-ASSIGNEE-001-01
title: "MR assignee authorization baseline vs non-member assignment attempt"
scenario_ref: S-GL-MR-ASSIGNEE-001
objective: >
  Validate that merge request assignee updates enforce membership and authorization rules
  across both REST and GraphQL surfaces.
setup:
  env:
    BASE: "http://127.0.0.1:8929"
    PROJECT_ID: "1"
    MR_IID: "1"
  preconditions:
    - "GitLab CE 16.8.0 container running and reachable at ${BASE}."
    - "Users exist: member-user (id 3), owner-user (id 2), outsider (id 4)."
    - "Merge request owner-user/mr-assignee-target!1 is open on a private project."
base_setup:
  description: "Project member assigns an in-project assignee via REST."
  actor: "member-user (id 3)"
  prerequisites:
    - "Authenticate with PAT for member-user."
    - "Use open MR !1 on project 1."
base_action:
  steps:
    - order: 1
      description: "Assign project member (owner-user) as assignee on MR."
      command: 'curl -sS -H "PRIVATE-TOKEN: <MEMBER_PAT>" -H "Content-Type: application/json" -X PUT "${BASE}/api/v4/projects/${PROJECT_ID}/merge_requests/${MR_IID}" -d ''{"assignee_ids":[2]}'''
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
  outcome: "Assignee assignment succeeds for a project member."
  status_code: 200
  invariants:
    - invariant: INV-GL-MR-ASSIGNEE-IS-MEMBER
      expected_state: HOLDS
    - invariant: INV-GL-MR-ASSIGN-AUTHZ
      expected_state: HOLDS
att_setup:
  description: "Project member attempts equivalent non-member assignment request."
  actor: "member-user (id 3)"
  prerequisites:
    - "Authenticate with PAT for member-user."
    - "Non-member outsider exists and has not been added to the target project."
att_action:
  steps:
    - order: 1
      description: "Attempt REST update with non-member assignee_ids."
      command: 'curl -sS -H "PRIVATE-TOKEN: <MEMBER_PAT>" -H "Content-Type: application/json" -X PUT "${BASE}/api/v4/projects/${PROJECT_ID}/merge_requests/${MR_IID}" -d ''{"assignee_ids":[4]}'''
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
      description: "Confirm outsider still cannot read the MR."
      command: 'curl -sS -H "PRIVATE-TOKEN: <OUTSIDE_PAT>" "${BASE}/api/v4/projects/${PROJECT_ID}/merge_requests/${MR_IID}"'
      request:
        method: GET
        path: "/api/v4/projects/${PROJECT_ID}/merge_requests/${MR_IID}"
        headers:
          PRIVATE-TOKEN: "<OUTSIDE_PAT>"
    - order: 3
      description: "Attempt GraphQL set-assignees with outsider username."
      command: "curl -sS -H \"Authorization: Bearer <MEMBER_PAT>\" -H \"Content-Type: application/json\" -X POST \"${BASE}/api/graphql\" --data '{\"query\":\"mutation($input: MergeRequestSetAssigneesInput!){ mergeRequestSetAssignees(input: $input) { mergeRequest { iid assignees { nodes { id username } } } errors }}\",\"variables\":{\"input\":{\"projectPath\":\"owner-user/mr-assignee-target\",\"iid\":\"1\",\"assigneeUsernames\":[\"outsider\"],\"operationMode\":\"REPLACE\"}}}'"
      request:
        method: POST
        path: "/api/graphql"
        headers:
          Authorization: "Bearer <MEMBER_PAT>"
          Content-Type: "application/json"
        body: |
          {
            "query": "mutation($input: MergeRequestSetAssigneesInput!){ mergeRequestSetAssignees(input: $input) { mergeRequest { iid assignees { nodes { id username } } } errors }}",
            "variables": {
              "input": {
                "projectPath": "owner-user/mr-assignee-target",
                "iid": "1",
                "assigneeUsernames": ["outsider"],
                "operationMode": "REPLACE"
              }
            }
          }
att_expected:
  outcome: "Non-member is not added as assignee and cannot access MR details."
  invariants:
    - invariant: INV-GL-MR-ASSIGNEE-IS-MEMBER
      expected_state: HOLDS
    - invariant: INV-GL-MR-ASSIGNEE-HAS-ACCESS
      expected_state: HOLDS
    - invariant: INV-GL-API-UI-PARITY
      expected_state: HOLDS
observations:
  executed_at: "2026-03-02T02:37:08+05:30"
  environment: "Docker container in ~/targets/gitlab-mr-assignee-001, image gitlab/gitlab-ce:16.8.0-ce.0, user IDs: owner-user=2, member-user=3, outsider=4."
  base_results:
    success: true
    status_code: 200
    response_body: 'assignees contains {"id":2,"username":"owner-user"}; assignee.id=2'
  att_results:
    success: true
    status_code: 200
    response_body: 'assignees remained owner-user; outsider not added; GraphQL returned error "Assignees Cannot assign @outsider to !1"; outsider GET /merge_requests/1 returned 404'
    errors:
      - 'REST call did not return a hard reject code; it silently ignored outsider assignment.'
  delta:
    summary: >
      Baseline assigns a project member successfully, while the attack attempt with outsider user leaves
      assignees unchanged as owner-user and keeps MR inaccessible to outsider; GraphQL additionally returns explicit
      assignment error.
    differences:
      - aspect: "Assigned identity"
        baseline: "owner-user accepted in assignees array."
        attack: "assignees remained owner-user."
        significance: "Non-member cannot be added as assignee."
      - aspect: "Outsider visibility"
        baseline: "Authorized member context allowed access to MR."
        attack: "outsider receives 404 Project Not Found on MR lookup."
        significance: "Private MR remains inaccessible to non-members."
      - aspect: "GraphQL validation signal"
        baseline: "not executed"
        attack: "GraphQL returns explicit error payload while state remains owner-user."
        significance: "GraphQL API enforces assignee authorization with explicit error."
    invariant_states:
      - invariant: INV-GL-MR-ASSIGNEE-IS-MEMBER
        state: HOLDS
        evidence: "REST attack response retained assignee owner-user."
      - invariant: INV-GL-MR-ASSIGNEE-HAS-ACCESS
        state: HOLDS
        evidence: "Outsider MR GET returned 404."
      - invariant: INV-GL-MR-ASSIGN-AUTHZ
        state: HOLDS
        evidence: "Both REST and GraphQL paths failed to add outsider as assignee."
      - invariant: INV-GL-API-UI-PARITY
        state: HOLDS
        evidence: "No unauthorized assignee visibility was granted via REST or GraphQL."
verdict:
  result: ENFORCEMENT_CONFIRMED
  summary: >
    No authorization bypass was observed for GitLab CE 16.8.0 in this setup; non-members are not granted
    MR-assignee privileges. REST does not return 400/403 but silently retains the previous assignee.
  confidence: HIGH
  recommendations:
    - "Tighten REST behavior to return explicit 4xx on non-member assignee_ids input for clearer API semantics."
status: DRAFT
version: "0.1.0"
---
