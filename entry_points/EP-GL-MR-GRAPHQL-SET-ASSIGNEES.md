---
id: EP-GL-MR-GRAPHQL-SET-ASSIGNEES
title: MR Set Assignees (GraphQL)
owner_concept: C-GL-MERGE-REQUEST
method: POST
path: /api/graphql
action: UPDATE
auth_required: true
status: ACTIVE
tangible_locations:
- kind: graphql
  web_url_template: https://{host}/api/graphql
  example_urls:
  - https://gitlab.com/api/graphql
  - https://gitlab.example.com/api/graphql
  mutation: mergeRequestSetAssignees
parameters:
- name: projectPath
  type: string
  required: true
- name: iid
  type: string
  required: true
- name: assigneeUsernames
  type: array
  required: true
- name: operationMode
  type: enum
  required: false
attacker_controlled_inputs:
- projectPath
- iid
- assigneeUsernames (any usernames)
- operationMode
governed_by_invariants:
- INV-GL-MR-ASSIGNEE-IS-MEMBER
- INV-GL-MR-ASSIGN-PERMISSION
description: Dedicated mutation for setting assignees
graphql_mutation: mergeRequestSetAssignees
---

## GraphQL Schema

```graphql
mutation mergeRequestSetAssignees($input: MergeRequestSetAssigneesInput!) {
  mergeRequestSetAssignees(input: $input) {
    mergeRequest {
      id
      assignees {
        nodes {
          id
          username
        }
      }
    }
    errors
  }
}

input MergeRequestSetAssigneesInput {
  projectPath: String!
  iid: String!
  assigneeUsernames: [String!]!
  operationMode: MutationOperationMode
}
```

## Security Concerns

- GraphQL uses usernames, not IDs - different input validation path
- Must resolve username → user → check membership
- operationMode: APPEND allows adding without replacing
- Each operation mode needs membership check

## Comparison with Other Surfaces

| Aspect | Web | REST API | GraphQL (This) |
|--------|-----|----------|----------------|
| Input format | dropdown ID | user ID (int) | username (string) |
| Input restriction | Members only | Any valid ID | Any valid username |
| Governed by invariant | ✓ (UI) | ⚠️ Unknown | ⚠️ Unknown |

## Audit Checklist

- [ ] Verify membership check in GraphQL resolver
- [ ] Verify parity with REST API behavior
- [ ] Verify parity with Web UI behavior
