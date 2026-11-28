---
id: EP-GL-MR-API-UPDATE
title: Merge Request Update (REST API)
owner_concept: C-GL-MERGE-REQUEST
method: PUT
path: /api/v4/projects/{project_id}/merge_requests/{mr_iid}
action: UPDATE
auth_required: true
status: ACTIVE
tangible_locations:
- kind: api_url
  web_url_template: https://{host}/api/v4/projects/{project_id}/merge_requests/{mr_iid}
  example_urls:
  - https://gitlab.com/api/v4/projects/278964/merge_requests/1
  - https://gitlab.example.com/api/v4/projects/42/merge_requests/123
parameters:
- name: project_id
  type: integer
  required: true
- name: mr_iid
  type: integer
  required: true
- name: assignee_id
  type: integer
  required: false
- name: assignee_ids
  type: array
  required: false
- name: reviewer_ids
  type: array
  required: false
- name: title
  type: string
  required: false
- name: description
  type: string
  required: false
attacker_controlled_inputs:
- assignee_id
- assignee_ids
- reviewer_ids
governed_by_invariants:
- INV-GL-MR-ASSIGNEE-IS-MEMBER
- INV-GL-MR-REVIEWER-IS-MEMBER
- INV-GL-API-UI-PARITY
description: Modify merge request (title, assignees, etc.)
cve_reference: CVE-2024-0456
---

## CVE-2024-0456 Analysis

### Attack Flow

1. Attacker is a non-member of upstream target project but can author MR from a fork
2. Attacker opens fork-origin MR into upstream project
3. Attacker identifies arbitrary user_id (e.g., 1) who is not validated against target-project membership policy in vulnerable path
4. Attacker sends: `PUT /api/v4/projects/{upstream_id}/merge_requests/{iid}?assignee_ids[]=1` (or deprecated `assignee_id=1`)
5. API responds `200` and assignee state persists in vulnerable versions
6. Assignment/notification side effects now occur under unauthorized actor topology

### Root Cause

- Web UI uses dropdown that only shows project members
- Developers assumed UI restriction = security
- API update path did not reliably bind assignee mutation to target-project membership/authorization context for fork-origin MR actors

### Parity Comparison

| Surface | Restricts to Members? | How? |
|---------|----------------------|------|
| Web UI (dropdown) | Yes | Dropdown only populated with members |
| **REST API** | **No (vulnerable path)** | Accepted assignee mutation in fork-origin non-member actor topology |
| GraphQL | No | Same pattern |
| CLI | No | Uses API |

### Security Side Effects

- Updates MR assignee(s) in database
- **Triggers notification email** to new assignee(s)
- Notification contains: MR title, description, project name, branch names
- If assignee is non-member of private project → **INFORMATION DISCLOSURE**
