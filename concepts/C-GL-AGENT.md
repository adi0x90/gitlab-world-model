---
id: C-GL-AGENT
name: Cluster Agent
status: ACTIVE
version: 1.0.0
promise: >
  A cluster agent is the execution-side identity for workspace provisioning and
  must be namespace-compatible with the workspace project.
attributes:
  - name: agent_id
    type: uuid
    sensitive: false
  - name: project_id
    type: uuid
    sensitive: false
  - name: root_namespace
    type: string
    sensitive: false
entry_points:
  - EP-GL-GQL-WORKSPACE-CREATE
invariants:
  - INV-GL-WORKSPACE-AGENT-NAMESPACE-MATCH
---

