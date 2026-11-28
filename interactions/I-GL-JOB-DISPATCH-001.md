---
id: I-GL-JOB-DISPATCH-001
name: Dispatch CI/CD Jobs to Runners
from_concept: C-GL-WORKER
to_concept: C-GL-JOB
action: CREATE
description: >
  The CI/CD coordinator dispatches pending jobs to available, appropriately
  tagged GitLab Runners. Each runner polls for assigned jobs and receives a
  job payload containing script, environment, and masked variable values.
  Secret variable values must be masked in logs.
entry_points:
- EP-GL-WORKER-ASSIGN
- EP-GL-WORKER-EXECUTE

data_flow:
- mode: READ
  concept: C-GL-PIPELINE
  attribute: pipeline_id
  notes: Jobs are dispatched in stage order within the parent pipeline.
- mode: READ
  concept: C-GL-JOB
  attribute: tags
  notes: Job tags matched against runner tags for assignment.
- mode: WRITE
  concept: C-GL-JOB
  attribute: status
  notes: Job status updated from pending to running when runner picks it up.

trust:
  user_input:
    - "Job script content from .gitlab-ci.yml (attacker-controlled)"
  validation_points:
    - "Runner must be registered and active for the project (shared, group, or project runner)"
    - "CI variable values containing secrets masked in job logs"
    - "Job timeout enforced to prevent hung runners"

key_transformations:
  - type: CREATE
    description: >
      Job payload dispatched to matching runner; job status transitions to running;
      job log stream begins.

pre_invariants:
- INV-GL-PIPELINE-CREATED
post_invariants:
- INV-GL-JOB-RUNNING

error_responses:
- code: 404
  condition: No runner available matching job tags
  response_body: "No matching runner found"
- code: 503
  condition: Runner polling endpoint unavailable
  response_body: "Service unavailable"

security_insights:
  red_flags:
    - "Shared runners execute code from all projects — namespace isolation between jobs is critical"
    - "Secrets in CI variables must never appear in job logs; masking must be configured"

status: ACTIVE
---
