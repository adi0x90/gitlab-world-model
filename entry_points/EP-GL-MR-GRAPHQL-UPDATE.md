---
id: EP-GL-MR-GRAPHQL-UPDATE
title: Merge Request Update (GraphQL)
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
  mutation: mergeRequestUpdate
attacker_controlled_inputs:
- merge request update payload (may include assignee updates)
governed_by_invariants:
- INV-GL-MR-ASSIGNEE-IS-MEMBER
- INV-GL-MR-ASSIGNEE-HAS-ACCESS
- INV-GL-API-UI-PARITY
description: Update merge request via GraphQL
graphql_mutation: mergeRequestUpdate
---

## Security Side Effects

- Merge request payload including assignees[]
- Notification triggers if assignees modified
