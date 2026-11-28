---
id: PRJ-GL-MR-ASSIGN-CLI-DEV-001
title: MR Assignment via CLI (Developer)
viewer_context:
  viewer: C-GL-USER
  role_tags:
  - authenticated
  - project_developer
surfaces:
- ref: EP-GL-MR-CLI-UPDATE
- ref: EP-GL-MR-CLI-CREATE
status: ACTIVE
assumptions:
  invariants:
  - INV-GL-API-UI-PARITY
  - INV-GL-MR-ASSIGNEE-IS-MEMBER
---

## Viewer Context
- viewer: C-GL-USER (authenticated via glab auth)
- role_tags: [authenticated, project_developer]
- relationship_tags: [project_member]
- access_level: Developer (30)

## Surface
- EP-GL-MR-CLI-UPDATE (glab mr update --assignee)
- EP-GL-MR-CLI-CREATE (glab mr create --assignee)

## Tangible Access Locations

```yaml
tangible_locations:
  - ep_ref: EP-GL-MR-CLI-UPDATE
    kind: cli
    command_template: "glab mr update {iid} --assignee {username}"
    example_commands:
      - "glab mr update 123 --assignee alice"
      - "glab mr update 42 --assignee bob,carol -R namespace/project"

  - ep_ref: EP-GL-MR-CLI-CREATE
    kind: cli
    command_template: "glab mr create --assignee {username} --title {title}"
    example_commands:
      - "glab mr create --assignee alice --title 'Feature' --source-branch feature"
```

## CLI Commands

### Assign via update
```bash
glab mr update 123 --assignee alice
glab mr update 123 --assignee alice,bob,charlie
```

### Assign at creation
```bash
glab mr create --assignee alice --title "Feature" --source-branch feature
```

## Underlying API Calls

CLI tools are wrappers around REST API:

```
glab mr update 123 --assignee alice
        ↓
    Resolve "alice" → user_id 456
        ↓
    PUT /api/v4/projects/{id}/merge_requests/123
    Body: {"assignee_ids": [456]}
        ↓
    Inherits API validation (or lack thereof)
```

## Can Do (inherited from API)

| Action | Target | Constraints | Governed By | Enforcement |
|--------|--------|-------------|-------------|-------------|
| SET_ASSIGNEE | C-GL-MERGE-REQUEST.assignee | **Any valid username** | INV-GL-MR-ASSIGNEE-IS-MEMBER | ❌ Via API (not enforced) |

## Cannot Do (expected but not enforced)

| Action | Reason | Enforced? |
|--------|--------|-----------|
| ASSIGN_NON_MEMBER | Should require membership | ❌ **NOT ENFORCED** (inherits API vuln) |
| ASSIGN_NONEXISTENT_USER | Username must resolve | ✓ CLI shows error |

## Security Inheritance Chain

```
CLI (glab)
    │
    ├── No validation logic
    │   "Just passes username to API"
    │
    ▼
REST API (EP-GL-MR-API-UPDATE)
    │
    ├── Should validate membership
    │   ❌ CVE-2024-0456: Didn't validate
    │
    ▼
Database
    │
    └── Stores any valid user_id
```

**Key Point**: CLI cannot be more secure than the API it calls.

## User Expectations vs Reality

### User Expectation
```
$ glab mr update 42 --assignee non-member
Error: non-member is not a project member
```

### Reality (if API vulnerable)
```
$ glab mr update 42 --assignee non-member
✓ Merge request updated
# non-member receives notification with MR details
```

## Comparison Across Surfaces

| Aspect | Web UI | REST API | GraphQL | CLI (This) |
|--------|--------|----------|---------|------------|
| Input | Dropdown | user_id | username/GID | username |
| Validates | UI restricts | ❌ No | ⚠️ Unknown | ❌ No (uses API) |
| Own validation | Yes (dropdown) | No | Unknown | No |

## Required Invariants (SSOT)
- INV-GL-MR-ASSIGNEE-IS-MEMBER (enforced at API level)
- INV-GL-API-UI-PARITY

## Key Insight

CLI tools provide **no additional security layer**:
- They don't validate inputs beyond basic formatting
- They trust the API to enforce business rules
- If API is vulnerable, CLI is vulnerable
- Users may have false confidence in CLI validation

## Audit Status
- [x] PRJ documents CLI as API wrapper
- [x] Noted security inheritance from API
- [ ] API vulnerability fixed (see EP-GL-MR-API-UPDATE)
