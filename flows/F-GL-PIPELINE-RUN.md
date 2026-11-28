---
id: F-GL-PIPELINE-RUN
name: CI/CD Pipeline Creation and Job Dispatch
actor: C-GL-USER
goal: >
  Allow an authorized project member to trigger a CI/CD pipeline from the
  repository's .gitlab-ci.yml configuration, with YAML parsed under resource
  bounds and jobs dispatched to available, appropriately tagged runners.
trigger:
  type: user_action
  description: >
    Pipeline triggered by a git push, a manual API call, or a scheduled trigger.
preconditions:
  - type: invariant
    invariant: INV-GL-USER-AUTHENTICATED
    description: Actor holds a valid authenticated session with Developer+ access.
  - type: invariant
    invariant: INV-GL-PARSER-RESOURCE-BOUND
    description: YAML parsing will be bounded to prevent resource exhaustion.
steps:
  - order: 1
    actor: C-GL-USER
    interaction: I-GL-PIPELINE-CREATE-001
    purpose: >
      Fetch .gitlab-ci.yml at the specified ref, parse YAML under resource bounds,
      validate the pipeline schema, derive jobs and stages, and create the pipeline
      record.
    pre:
      - INV-GL-USER-AUTHENTICATED
      - INV-GL-PARSER-RESOURCE-BOUND
    post:
      - INV-GL-PIPELINE-CREATED
  - order: 2
    actor: C-GL-WORKER
    interaction: I-GL-JOB-DISPATCH-001
    purpose: >
      Queue derived jobs and dispatch them to available tagged runners in stage
      order; mask CI secret variables in job logs.
    pre:
      - INV-GL-PIPELINE-CREATED
    post:
      - INV-GL-JOB-RUNNING
postconditions:
  - type: invariant
    invariant: INV-GL-JOB-RUNNING
    description: Jobs dispatched to runners and actively executing.
  - type: custom
    description: Protected CI variables injected only for pipelines on protected refs.
status: ACTIVE
---
