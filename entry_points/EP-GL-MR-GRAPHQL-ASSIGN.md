---
id: EP-GL-MR-GRAPHQL-ASSIGN
title: Merge Request Set Assignees (GraphQL)
owner_concept: C-GL-MERGE-REQUEST
method: POST
path: /api/graphql
action: UPDATE
auth_required: true
status: DRAFT
tangible_locations:
- kind: graphql
  web_url_template: https://{host}/api/graphql
  example_urls:
  - https://gitlab.com/api/graphql
  mutation: mergeRequestSetAssignees
attacker_controlled_inputs:
- assigneeIds (user IDs)
- mergeRequestId
- projectPath
governed_by_invariants:
- INV-GL-MR-ASSIGNEE-IS-MEMBER
- INV-GL-MR-ASSIGNEE-HAS-ACCESS
- INV-GL-API-UI-PARITY
description: Set merge request assignees via GraphQL
graphql_mutation: mergeRequestSetAssignees
---

## Vulnerability Mapping

- **CVE-2024-0456**: Same class as REST if membership checks are missing in GraphQL resolver/service.

## Security Side Effects

- Merge request payload including assignees[]
- Side effects: notifications to assignees (may leak MR details if unauthorized)
