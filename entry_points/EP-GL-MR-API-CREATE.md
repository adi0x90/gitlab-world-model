---
id: EP-GL-MR-API-CREATE
title: Merge Request Create (REST API)
owner_concept: C-GL-MERGE-REQUEST
method: POST
path: /api/v4/projects/{project_id}/merge_requests
action: CREATE
auth_required: true
status: ACTIVE
tangible_locations:
- kind: api_url
  web_url_template: https://{host}/api/v4/projects/{project_id}/merge_requests
  example_urls:
  - https://gitlab.com/api/v4/projects/278964/merge_requests
  - https://gitlab.example.com/api/v4/projects/42/merge_requests
parameters:
- name: project_id
  type: integer
  required: true
- name: source_branch
  type: string
  required: true
- name: target_branch
  type: string
  required: true
- name: title
  type: string
  required: true
- name: description
  type: string
  required: false
- name: assignee_id
  type: integer
  required: false
- name: assignee_ids
  type: array
  required: false
- name: reviewer_ids
  type: array
  required: false
attacker_controlled_inputs:
- assignee_id
- assignee_ids
- reviewer_ids
governed_by_invariants:
- INV-GL-MR-ASSIGNEE-IS-MEMBER
- INV-GL-MR-REVIEWER-IS-MEMBER
- INV-GL-MR-AUTHOR-PROJECT-ACCESS
- INV-GL-API-UI-PARITY
description: Open new merge request
---

## CVE-2024-0456 Topology Note

The confirmed bypass path is topology-sensitive: a non-member fork author opens
an MR into an upstream project, then mutates assignees through update APIs.
CREATE still matters because it establishes the fork-origin MR object used by
the bypass chain.

### Attack Flow (fork-origin setup)

1. Attacker is a non-member of upstream target project
2. Attacker forks upstream project and creates MR into upstream via API:
   ```
   POST /api/v4/projects/{fork_id}/merge_requests
   {"source_branch":"poc","target_project_id":{upstream_id},"target_branch":"main","title":"..."}
   ```
3. MR is created in upstream context with source_project_id=fork_id
4. Attacker then uses EP-GL-MR-API-UPDATE to mutate assignees in vulnerable versions

### Parity Comparison

| Surface | Restricts Assignee to Members? | Method |
|---------|-------------------------------|--------|
| Web UI (create form) | Yes | Dropdown |
| **REST API (this)** | Needs audit | - |
| GraphQL | Needs audit | - |

### Security Side Effects

- Creates new MR in database
- If assignee_id/assignee_ids provided: Sets assignee(s), triggers notification email
- Notification contains: MR title, description, project name, branch names
