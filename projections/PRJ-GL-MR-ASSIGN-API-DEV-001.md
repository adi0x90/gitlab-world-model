---
id: PRJ-GL-MR-ASSIGN-API-DEV-001
title: MR Assignment via REST API (Developer)
viewer_context:
  viewer: C-GL-USER
  role_tags:
  - authenticated
  - project_developer
surfaces:
- ref: EP-GL-MR-API-UPDATE
- ref: EP-GL-MR-API-CREATE
status: ACTIVE
assumptions:
  invariants:
  - INV-GL-API-UI-PARITY
  - INV-GL-MR-ASSIGN-PERMISSION
  - INV-GL-MR-ASSIGNEE-IS-MEMBER
  - INV-GL-MR-AUTHOR-PROJECT-ACCESS
  - INV-GL-MR-REVIEWER-IS-MEMBER
---

## Viewer Context
- viewer: C-GL-USER (authenticated)
- role_tags: [authenticated, project_developer]
- relationship_tags: [project_member]
- access_level: Developer (30)

## Surface
- EP-GL-MR-API-UPDATE (PUT /api/v4/projects/{id}/merge_requests/{iid})
- EP-GL-MR-API-CREATE (POST /api/v4/projects/{id}/merge_requests)

## Tangible Access Locations

```yaml
tangible_locations:
  - ep_ref: EP-GL-MR-API-UPDATE
    kind: api_url
    web_url_template: "https://{host}/api/v4/projects/{project_id}/merge_requests/{iid}"
    example_urls:
      - "https://gitlab.com/api/v4/projects/278964/merge_requests/1"

  - ep_ref: EP-GL-MR-API-CREATE
    kind: api_url
    web_url_template: "https://{host}/api/v4/projects/{project_id}/merge_requests"
    example_urls:
      - "https://gitlab.com/api/v4/projects/278964/merge_requests"
```

## Can Do (with governing invariants)

| Action | Target | Constraints | Governing Invariant | Enforcement |
|--------|--------|-------------|---------------------|-------------|
| CREATE_MR | C-GL-MERGE-REQUEST | In projects where developer | INV-GL-MR-AUTHOR-PROJECT-ACCESS | ✓ Enforced |
| UPDATE_MR | C-GL-MERGE-REQUEST | Own MR or has permission | INV-GL-MR-ASSIGN-PERMISSION | ✓ Enforced |
| SET_ASSIGNEE | C-GL-MERGE-REQUEST.assignee | **Any valid user_id** | INV-GL-MR-ASSIGNEE-IS-MEMBER | ❌ **NOT ENFORCED** |
| SET_REVIEWER | C-GL-MERGE-REQUEST.reviewer | **Any valid user_id** | INV-GL-MR-REVIEWER-IS-MEMBER | ❌ **NOT ENFORCED** |

## Cannot Do (expected restrictions)

| Action | Reason | Enforced? |
|--------|--------|-----------|
| ASSIGN_NON_MEMBER | Assignee must be project member | ❌ **NOT ENFORCED** (CVE-2024-0456) |
| ASSIGN_DEACTIVATED_USER | User must be active | ⚠️ Unknown |
| ASSIGN_BOT_USER | Bots may not be assignable | ⚠️ Unknown |

## Vulnerability: What Developer CAN Do (but shouldn't)

```
Expected (secure):
  Developer can assign: [alice, bob, charlie]  ← project members only

Actual (vulnerable):
  Developer can assign: [any_user_with_valid_id]  ← no membership check
```

## Side Effects of Assignment

When developer assigns user X to MR:
1. X is set as assignee in database
2. X receives notification email containing:
   - MR title
   - MR description
   - Project name
   - Source/target branch names
   - Link to MR

If X is non-member of private project → **Information Disclosure**

## Comparison: Web UI vs API for Same Viewer

| Aspect | PRJ-GL-MR-ASSIGN-WEB-DEV-001 | This PRJ (API) |
|--------|------------------------------|----------------|
| Can assign members | ✓ Yes | ✓ Yes |
| Can assign non-members | ❌ No (dropdown) | ✓ **Yes** (no check) |
| Governed by invariant | ✓ (via UI) | ❌ Missing |
| **PARITY** | | ❌ **VIOLATION** |

## Required Invariants (SSOT)
- INV-GL-MR-ASSIGNEE-IS-MEMBER
- INV-GL-MR-REVIEWER-IS-MEMBER
- INV-GL-API-UI-PARITY

## Audit Status
- [x] PRJ documents the gap
- [ ] API backend validates membership
- [ ] Parity with Web UI confirmed
