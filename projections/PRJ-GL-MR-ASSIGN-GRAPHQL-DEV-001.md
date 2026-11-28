---
id: PRJ-GL-MR-ASSIGN-GRAPHQL-DEV-001
title: MR Assignment via GraphQL (Developer)
viewer_context:
  viewer: C-GL-USER
  role_tags:
  - authenticated
  - project_developer
surfaces:
- ref: EP-GL-MR-GRAPHQL-SET-ASSIGNEES
- ref: EP-GL-MR-GRAPHQL-UPDATE
- ref: EP-GL-MR-GRAPHQL-CREATE
status: ACTIVE
assumptions:
  invariants:
  - INV-GL-API-UI-PARITY
  - INV-GL-MR-ASSIGNEE-IS-MEMBER
  - INV-GL-MR-REVIEWER-IS-MEMBER
---

## Viewer Context
- viewer: C-GL-USER (authenticated)
- role_tags: [authenticated, project_developer]
- relationship_tags: [project_member]
- access_level: Developer (30)

## Surface
- EP-GL-MR-GRAPHQL-SET-ASSIGNEES (mergeRequestSetAssignees mutation)
- EP-GL-MR-GRAPHQL-UPDATE (mergeRequestUpdate mutation)
- EP-GL-MR-GRAPHQL-CREATE (mergeRequestCreate mutation)

## Tangible Access Locations

```yaml
tangible_locations:
  - ep_ref: EP-GL-MR-GRAPHQL-SET-ASSIGNEES
    kind: graphql
    web_url_template: "https://{host}/api/graphql"
    example_urls:
      - "https://gitlab.com/api/graphql"
    mutation: "mergeRequestSetAssignees"

  - ep_ref: EP-GL-MR-GRAPHQL-UPDATE
    kind: graphql
    web_url_template: "https://{host}/api/graphql"
    mutation: "mergeRequestUpdate"

  - ep_ref: EP-GL-MR-GRAPHQL-CREATE
    kind: graphql
    web_url_template: "https://{host}/api/graphql"
    mutation: "mergeRequestCreate"
```

## GraphQL Mutations

### mergeRequestSetAssignees
```graphql
mutation {
  mergeRequestSetAssignees(input: {
    projectPath: "namespace/project"
    iid: "1"
    assigneeUsernames: ["any_username"]  # ⚠️ Attacker-controlled
  }) {
    mergeRequest { assignees { nodes { username } } }
    errors
  }
}
```

### mergeRequestUpdate
```graphql
mutation {
  mergeRequestUpdate(input: {
    projectPath: "namespace/project"
    iid: "1"
    assigneeIds: ["gid://gitlab/User/456"]  # ⚠️ Attacker-controlled
  }) {
    mergeRequest { assignees { nodes { username } } }
    errors
  }
}
```

## Can Do (with governing invariants)

| Action | Target | Constraints | Governing Invariant | Enforcement |
|--------|--------|-------------|---------------------|-------------|
| SET_ASSIGNEE_BY_USERNAME | C-GL-MERGE-REQUEST.assignee | **Any valid username** | INV-GL-MR-ASSIGNEE-IS-MEMBER | ⚠️ Unknown |
| SET_ASSIGNEE_BY_ID | C-GL-MERGE-REQUEST.assignee | **Any valid user GID** | INV-GL-MR-ASSIGNEE-IS-MEMBER | ⚠️ Unknown |
| SET_REVIEWER | C-GL-MERGE-REQUEST.reviewer | **Any valid user** | INV-GL-MR-REVIEWER-IS-MEMBER | ⚠️ Unknown |

## Cannot Do (expected restrictions)

| Action | Reason | Enforced? |
|--------|--------|-----------|
| ASSIGN_NON_MEMBER | Assignee must be project member | ⚠️ **AUDIT REQUIRED** |
| ASSIGN_NONEXISTENT_USER | Username/ID must resolve | ✓ GraphQL validation |

## GraphQL-Specific Considerations

### Different Input Format
- REST API: `assignee_id: 456` (integer)
- GraphQL: `assigneeUsernames: ["alice"]` or `assigneeIds: ["gid://gitlab/User/456"]`

### Validation Path
```
Username input → Resolve to User → Check membership?
                                          ↓
                              ⚠️ This step may be missing
```

### operationMode Variants
```graphql
input MergeRequestSetAssigneesInput {
  operationMode: REPLACE | APPEND | REMOVE
}
```
Each mode needs membership validation:
- REPLACE: New assignees must be members
- APPEND: Added assignees must be members
- REMOVE: No membership check needed (removing is safe)

## Comparison Across Surfaces

| Aspect | Web UI | REST API | GraphQL (This) |
|--------|--------|----------|----------------|
| Input format | Dropdown ID | Integer ID | Username or GID |
| Restricts to members | ✓ (dropdown) | ❌ No | ⚠️ Unknown |
| Validation location | UI | None | ⚠️ Unknown |

## Required Invariants (SSOT)
- INV-GL-MR-ASSIGNEE-IS-MEMBER
- INV-GL-MR-REVIEWER-IS-MEMBER
- INV-GL-API-UI-PARITY

## Audit Checklist
- [ ] Check mergeRequestSetAssignees resolver for membership validation
- [ ] Check mergeRequestUpdate resolver for membership validation
- [ ] Check mergeRequestCreate resolver for membership validation
- [ ] Verify APPEND mode validates new assignees
- [ ] Confirm parity with REST API behavior
- [ ] Confirm parity with Web UI behavior
