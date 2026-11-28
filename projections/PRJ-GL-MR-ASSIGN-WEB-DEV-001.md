---
id: PRJ-GL-MR-ASSIGN-WEB-DEV-001
title: MR Assignment via Web UI (Developer)
viewer_context:
  viewer: C-GL-USER
  role_tags:
  - authenticated
  - project_developer
surfaces:
- ref: EP-GL-MR-WEB-SIDEBAR-ASSIGN
- ref: EP-GL-MR-WEB-UPDATE
- ref: EP-GL-MR-WEB-CREATE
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
- EP-GL-MR-WEB-SIDEBAR-ASSIGN (Sidebar dropdown)
- EP-GL-MR-WEB-UPDATE (Edit form)
- EP-GL-MR-WEB-CREATE (Create form)

## Tangible Access Locations

```yaml
tangible_locations:
  - ep_ref: EP-GL-MR-WEB-SIDEBAR-ASSIGN
    kind: web_url
    web_url_template: "https://{host}/{namespace}/{project}/-/merge_requests/{iid}"
    example_urls:
      - "https://gitlab.com/gitlab-org/gitlab/-/merge_requests/1"
    notes: "Assignee dropdown in right sidebar"

  - ep_ref: EP-GL-MR-WEB-CREATE
    kind: web_url
    web_url_template: "https://{host}/{namespace}/{project}/-/merge_requests/new"
    example_urls:
      - "https://gitlab.com/gitlab-org/gitlab/-/merge_requests/new"

  - ep_ref: EP-GL-MR-WEB-UPDATE
    kind: web_url
    web_url_template: "https://{host}/{namespace}/{project}/-/merge_requests/{iid}/edit"
    example_urls:
      - "https://gitlab.com/gitlab-org/gitlab/-/merge_requests/1/edit"
```

## Can Do (with governing invariants)

| Action | Target | Constraints | Governing Invariant | Enforcement |
|--------|--------|-------------|---------------------|-------------|
| CREATE_MR | C-GL-MERGE-REQUEST | In projects where developer | INV-GL-MR-AUTHOR-PROJECT-ACCESS | ✓ Enforced |
| UPDATE_MR | C-GL-MERGE-REQUEST | Own MR or has permission | INV-GL-MR-ASSIGN-PERMISSION | ✓ Enforced |
| SET_ASSIGNEE | C-GL-MERGE-REQUEST.assignee | **Members only (dropdown)** | INV-GL-MR-ASSIGNEE-IS-MEMBER | ✓ Via UI |
| SET_REVIEWER | C-GL-MERGE-REQUEST.reviewer | **Members only (dropdown)** | INV-GL-MR-REVIEWER-IS-MEMBER | ✓ Via UI |

## Cannot Do (restrictions enforced by UI)

| Action | Reason | How Enforced |
|--------|--------|--------------|
| ASSIGN_NON_MEMBER | Dropdown only shows members | UI restriction |
| TYPE_ARBITRARY_USERNAME | Dropdown is select, not text input | UI element type |

## UI Restriction Details

### Dropdown Population
```
Request: GET /api/v4/projects/{id}/members?per_page=100
         or /autocomplete/users?project_id={id}
Response: Only users with project membership
Effect: Dropdown <select> only contains member options
```

### Limitation of UI Restriction
```
⚠️ UI restrictions are NOT security controls

The dropdown prevents ACCIDENTAL assignment of non-members.
It does NOT prevent INTENTIONAL bypass via API.

Security must be enforced at backend, not UI.
```

## Comparison with API Surface

| Aspect | This PRJ (Web) | PRJ-GL-MR-ASSIGN-API-DEV-001 |
|--------|----------------|------------------------------|
| Input method | Dropdown (restricted) | JSON body (unrestricted) |
| Can assign non-members | ❌ No | ✓ **Yes** |
| Restriction type | UI (client-side) | None |
| Security | **False sense** | Vulnerable |

## Key Insight

The Web UI creates a **false sense of security**:
- Developers see dropdown with only members
- Developers assume "system enforces membership"
- In reality, API has no such enforcement
- Attackers bypass UI by calling API directly

## Required Invariants (SSOT)
- INV-GL-MR-ASSIGNEE-IS-MEMBER
- INV-GL-MR-REVIEWER-IS-MEMBER
- INV-GL-API-UI-PARITY (Web and API should behave identically)

## Parity Requirement

For INV-GL-API-UI-PARITY to be satisfied:
- If Web UI restricts to members → API must validate membership
- The restriction must be in the **backend**, not the UI
- UI dropdown is convenience, not control
