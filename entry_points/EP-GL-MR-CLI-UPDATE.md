---
id: EP-GL-MR-CLI-UPDATE
title: Merge Request Update (CLI)
owner_concept: C-GL-MERGE-REQUEST
method: CLI
path: glab mr update <mr_id> --assignee <username>
action: UPDATE
auth_required: true
status: ACTIVE
tangible_locations:
- kind: cli
  command_template: glab mr update {mr_iid} --assignee {username} -R {namespace}/{project}
  example_commands:
  - glab mr update 123 --assignee alice -R gitlab-org/gitlab
  - glab mr update 42 --assignee bob,carol
parameters:
- name: mr_id
  type: positional
  required: true
- name: --assignee
  type: flag
  required: false
- name: -R / --repo
  type: flag
  required: false
attacker_controlled_inputs:
- mr_id
- assignee (any username)
- repo
governed_by_invariants:
- INV-GL-MR-ASSIGNEE-IS-MEMBER
description: Update MR via glab CLI
notes: Inherits API validation (or lack thereof)
underlying_api: EP-GL-MR-API-UPDATE
---

## CLI Command Examples

```bash
# Assign single user
glab mr update 123 --assignee alice

# Assign multiple users
glab mr update 123 --assignee alice,bob

# With explicit project
glab mr update 123 --assignee alice -R namespace/project
```

## Underlying API Call

```
PUT /api/v4/projects/{project}/merge_requests/{mr_id}
Body: {"assignee_ids": [<resolved_user_ids>]}
```

## Security Inheritance

CLI tools inherit the security posture of the APIs they call.

| Aspect | CLI Behavior | Inherited From |
|--------|--------------|----------------|
| Membership validation | ⚠️ None | EP-GL-MR-API-UPDATE |
| Input restrictions | None | API accepts any |
| Notification trigger | Yes | API behavior |

### Enforcement Location

- NOT in CLI (CLI just passes through)
- MUST be in API (EP-GL-MR-API-UPDATE)

## Attack Scenario via CLI

```bash
# Attacker with glab configured
# "victim" is NOT a member of private-project

glab mr update 42 --assignee victim -R company/private-project

# If API doesn't validate membership:
# - Request succeeds
# - victim receives notification
# - Information disclosure achieved
```

## Comparison with Other Surfaces

| Surface | Adds Validation? | Relies On |
|---------|-----------------|-----------|
| Web UI | Dropdown restriction | Backend + UI |
| REST API | Should validate | Backend only |
| GraphQL | Should validate | Backend only |
| **CLI** | **None** | **API entirely** |
