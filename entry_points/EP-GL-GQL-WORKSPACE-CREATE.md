---
id: EP-GL-GQL-WORKSPACE-CREATE
title: Workspace Create Mutation
owner_concept: C-GL-WORKSPACE
method: GraphQL
path: "mutation WorkspaceCreate(input: WorkspaceCreateInput!)"
action: CREATE
auth_required: true
parameters:
  - name: cluster_agent_id
    type: string
    required: true
  - name: project_id
    type: string
    required: true
  - name: devfile_ref
    type: string
    required: true
  - name: devfile_path
    type: string
    required: true
  - name: editor
    type: string
    required: true
  - name: desired_state
    type: string
    required: true
  - name: max_hours_before_termination
    type: integer
    required: true
attacker_controlled_inputs:
  - cluster_agent_id
  - project_id
  - devfile_ref
  - devfile_path
  - editor
  - desired_state
tangible_locations:
  - kind: api_url
    web_url_template: https://{host}/api/graphql
    example_urls:
      - https://gitlab.example.com/api/graphql
governed_by_invariants:
  - INV-GL-WORKSPACE-CREATE-AUTHORIZED
  - INV-GL-WORKSPACE-AGENT-NAMESPACE-MATCH
  - INV-GL-DEVFILE-SOURCE-BOUND-TO-REPO-REF
  - INV-GL-WORKSPACE-CONFIG-BOUNDARY-ENFORCED
status: ACTIVE
---
