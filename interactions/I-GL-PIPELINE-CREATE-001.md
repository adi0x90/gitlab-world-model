---
id: I-GL-PIPELINE-CREATE-001
name: Create CI/CD Pipeline
from_concept: C-GL-USER
to_concept: C-GL-PIPELINE
action: CREATE
description: >
  A pipeline is created from the `.gitlab-ci.yml` configuration file at the
  specified ref. The YAML is fetched, parsed (with resource bounds), validated
  against the pipeline schema, and jobs are derived. Variable interpolation
  is applied; secrets from CI/CD variables are injected only into authorized
  job environments.
entry_points:
- EP-GL-PIPELINE-API-CREATE
- EP-GL-REPO-API-PUSH

data_flow:
- mode: READ
  concept: C-GL-MEMBERSHIP
  attribute: access_level
  notes: Requester must have at least Developer access to trigger pipelines.
- mode: READ
  concept: C-GL-FILE
  attribute: content
  notes: .gitlab-ci.yml YAML content fetched from repository at the specified ref.
- mode: CREATE
  concept: C-GL-PIPELINE
  attribute: pipeline_record
  notes: Pipeline record created with derived jobs, stages, and variables.

trust:
  user_input:
    - ".gitlab-ci.yml content from repository (attacker-controlled YAML)"
    - "ref from request body (branch or tag to run pipeline on)"
    - "variables from request body (user-supplied pipeline variables)"
  validation_points:
    - "YAML parse depth and size bounded to prevent ReDoS/DoS"
    - "Job names and script values treated as untrusted; not shell-interpolated without escaping"
    - "Protected CI/CD variables injected only for pipelines on protected refs"

key_transformations:
  - type: CREATE
    description: >
      Pipeline record created; jobs derived from validated YAML configuration;
      jobs queued for dispatcher for execution.

pre_invariants:
- INV-GL-USER-AUTHENTICATED
- INV-GL-MR-CREATE-PERMISSION
- INV-GL-PARSER-RESOURCE-BOUND
post_invariants:
- INV-GL-PIPELINE-CREATED
related_interactions:
  - I-GL-JOB-DISPATCH-001

error_responses:
- code: 400
  condition: .gitlab-ci.yml is invalid or cannot be parsed
  response_body: "Invalid YAML syntax"
- code: 403
  condition: Requester lacks permission to run pipelines
  response_body: "Insufficient permissions to create a new pipeline"

security_insights:
  red_flags:
    - "Protected CI/CD variables (secrets) must never be exposed to pipelines on unprotected branches"
    - "YAML anchors and aliases can cause exponential parsing complexity (YAML bomb)"

status: ACTIVE
---
