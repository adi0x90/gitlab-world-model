---
id: F-GL-WORKSPACE-CREATE-PIPELINE
name: Workspace Create Pipeline
actor: C-GL-USER
goal: Create a workspace from a repository devfile without crossing trust boundaries.
trigger:
  type: user_action
  description: User invokes GraphQL WorkspaceCreate mutation.
preconditions:
  - type: invariant
    invariant: INV-GL-WORKSPACE-CREATE-AUTHORIZED
    description: Caller has workspace create permission.
  - type: invariant
    invariant: INV-GL-DEVFILE-SOURCE-BOUND-TO-REPO-REF
    description: Devfile source must resolve to repository ref/path.
steps:
  - order: 1
    actor: C-GL-USER
    interaction: I-GL-AUTHORIZE-WORKSPACE-CREATE-001
    purpose: Enforce create permission and policy gate.
    post:
      - INV-GL-WORKSPACE-CREATE-AUTHORIZED
  - order: 2
    actor: C-GL-PROJECT
    interaction: I-GL-FETCH-DEVFILE-001
    purpose: Load devfile bytes from requested repository location.
    post:
      - INV-GL-DEVFILE-SOURCE-BOUND-TO-REPO-REF
  - order: 3
    actor: C-GL-DEVFILE-PROCESSOR
    interaction: I-GL-VALIDATE-DEVFILE-PRE-FLAT-001
    purpose: Block unsupported schema versions and parent inheritance.
    post:
      - INV-GL-DEVFILE-SCHEMA-VERSION-ENFORCED
      - INV-GL-DEVFILE-PARENT-INHERITANCE-BLOCKED
  - order: 4
    actor: C-GL-DEVFILE-PROCESSOR
    interaction: I-GL-FLATTEN-DEVFILE-001
    purpose: Produce processed devfile only after prechecks.
    pre:
      - INV-GL-DEVFILE-FLATTEN-GATED-BY-PRECHECK
  - order: 5
    actor: C-GL-DEVFILE-PROCESSOR
    interaction: I-GL-VALIDATE-DEVFILE-POST-FLAT-001
    purpose: Enforce post-flatten structure and reserved-prefix rules.
    post:
      - INV-GL-DEVFILE-POST-FLATTEN-CONSTRAINTS-ENFORCED
      - INV-GL-DEVFILE-RESERVED-PREFIX-BLOCKED
  - order: 6
    actor: C-GL-WORKSPACE-PROVISIONER
    interaction: I-GL-PROVISION-WORKSPACE-001
    purpose: Persist workspace in bounded provisioning scope.
    pre:
      - INV-GL-WORKSPACE-PROVISION-CONFINED-ROOT
      - INV-GL-WORKSPACE-PROVISION-LEAST-PRIVILEGE
postconditions:
  - type: invariant
    invariant: INV-GL-WORKSPACE-CONFIG-BOUNDARY-ENFORCED
    description: Create path resisted devfile-driven bypass attempts.
status: ACTIVE
---
