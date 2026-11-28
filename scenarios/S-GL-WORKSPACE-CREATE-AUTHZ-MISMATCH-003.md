---
id: S-GL-WORKSPACE-CREATE-AUTHZ-MISMATCH-003
title: Workspace Create With Cross-Namespace Agent
hypothesis: INV-GL-WORKSPACE-AGENT-NAMESPACE-MATCH
targeted_invariants:
  - INV-GL-WORKSPACE-CREATE-AUTHORIZED
  - INV-GL-WORKSPACE-AGENT-NAMESPACE-MATCH
targeted_concepts:
  - C-GL-USER
  - C-GL-PROJECT
  - C-GL-AGENT
attack_vector:
  anchor:
    type: entry_point
    ref: EP-GL-GQL-WORKSPACE-CREATE
    description: Workspace create GraphQL mutation.
  manipulation:
    type: mutate_param
    details: >
      Send project_id and cluster_agent_id that do not share a root namespace.
  parameter_bindings:
    - name: project_id
      value: project-in-root-a
    - name: cluster_agent_id
      value: agent-in-root-b
  negative_sequence:
    description: Namespace compatibility check is skipped or not enforced.
    expected_rejection:
      - invariant: INV-GL-WORKSPACE-AGENT-NAMESPACE-MATCH
        at: I-GL-AUTHORIZE-WORKSPACE-CREATE-001
        error_code: 400
expected_outcome:
  if_vulnerable: Workspace create proceeds despite cross-namespace mismatch.
  if_secure: Mutation fails with argument or authorization error before create.
status: DRAFT
---
