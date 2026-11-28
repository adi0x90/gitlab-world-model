---
id: C-GL-JOB
name: CI/CD Job
status: ACTIVE
version: 1.0.0
archetype: Execution/Task
promise: >
  A single CI/CD job within a pipeline stage. Jobs run on a GitLab Runner in
  an isolated environment. Job logs and artifacts are produced by user-defined
  scripts; log output is rendered as HTML in the UI and must be sanitized.
attributes:
- name: job_id
  type: string
  description: Unique job identifier
  sensitive: false
- name: pipeline_id
  type: reference
  description: Pipeline this job belongs to
  sensitive: false
- name: name
  type: string
  description: Job name from .gitlab-ci.yml (attacker-controlled)
  sensitive: false
- name: stage
  type: string
  description: Pipeline stage the job belongs to
  sensitive: false
- name: status
  type: enum
  enum_values:
  - created
  - pending
  - running
  - failed
  - success
  description: Current job execution status
  sensitive: false
- name: runner_id
  type: reference
  description: Runner assigned to execute this job
  sensitive: false
- name: artifacts_expire_at
  type: timestamp
  description: When job artifacts will be deleted
  sensitive: false
invariants:
- INV-GL-HTML-OUTPUT-CONTEXT-ENCODING-ENFORCED
entry_points:
- EP-GL-JOB-API-READ
- EP-GL-JOB-API-ARTIFACT-DOWNLOAD
- EP-GL-WORKER-ASSIGN
- EP-GL-WORKER-EXECUTE
---
