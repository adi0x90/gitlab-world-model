---
id: EP-GL-MR-WEB-SIDEBAR-ASSIGN
title: MR Assignment via Web Sidebar
owner_concept: C-GL-MERGE-REQUEST
method: POST
path: /{namespace}/{project}/-/merge_requests/{iid}
action: UPDATE
auth_required: true
status: ACTIVE
tangible_locations:
- kind: web_url
  web_url_template: https://{host}/{namespace}/{project}/-/merge_requests/{iid}
  example_urls:
  - https://gitlab.com/gitlab-org/gitlab/-/merge_requests/1
  - https://gitlab.example.com/company/project/-/merge_requests/42
  notes: Assignee dropdown in right sidebar
parameters:
- name: project_id
  type: path
  required: true
- name: mr_iid
  type: path
  required: true
- name: assignee_id
  type: body
  required: false
attacker_controlled_inputs:
- assignee_id (restricted by UI dropdown)
governed_by_invariants:
- INV-GL-MR-ASSIGNEE-IS-MEMBER
- INV-GL-MR-ASSIGN-PERMISSION
description: Quick-assign via sidebar dropdown
ui_element: Dropdown in sidebar
---

## UI Restriction Details

```
Dropdown population: GET /autocomplete/users?project_id={id}&active=true
Response: Only users who are project members
Effect: User cannot SELECT a non-member in UI
Bypass: Call API directly with arbitrary assignee_id
```

## Security Notes

- UI dropdown provides UX convenience, NOT security
- The dropdown restriction means users don't accidentally assign non-members
- Malicious actors can bypass UI by calling API directly
- Backend MUST validate membership regardless of request source

## Security Side Effects

- Triggers notification email to assignee
- Notification contains: MR title, description, project name, branches
- If assignee is non-member of private project → information disclosure

## Comparison with API Surfaces

| Aspect | This Surface (Web) | API Surface |
|--------|-------------------|-------------|
| Input restriction | Dropdown (members only) | Any user_id |
| UX | Guided | Freeform |
| Security reliance | **Must not rely on dropdown** | N/A |
| Backend validation needed | YES | YES |
