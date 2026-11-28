---
id: C-GL-PIPELINE
name: CI/CD Pipeline
status: ACTIVE
version: 1.0.0
archetype: Workflow/Execution
promise: >
  A CI/CD pipeline is a sequence of jobs triggered by a Git push, schedule,
  or manual action. The pipeline definition is read from `.gitlab-ci.yml`
  (attacker-controlled file in the repository); YAML parsing and job
  configuration must be resource-bounded to prevent DoS.
attributes:
- name: pipeline_id
  type: string
  description: Unique pipeline identifier
  sensitive: false
- name: project_id
  type: reference
  description: Project the pipeline belongs to
  sensitive: false
- name: ref
  type: string
  description: Git ref (branch, tag, commit SHA) that triggered the pipeline
  sensitive: false
- name: status
  type: enum
  enum_values:
  - created
  - pending
  - running
  - failed
  - success
  - canceled
  description: Current pipeline execution status
  sensitive: false
- name: triggered_by
  type: reference
  description: User or system that triggered the pipeline
  sensitive: false
- name: config_source
  type: string
  description: Path to CI configuration file (default .gitlab-ci.yml)
  sensitive: false
invariants:
- INV-GL-USER-AUTHENTICATED
- INV-GL-PARSER-RESOURCE-BOUND
entry_points:
- EP-GL-PIPELINE-API-CREATE
- EP-GL-PIPELINE-API-READ
- EP-GL-WORKER-EXECUTE
---
