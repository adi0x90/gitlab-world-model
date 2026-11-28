---
id: PRJ-GL-WORKSPACE-CREATE-DEVELOPER-001
title: Workspace Create Surface (Developer View)
viewer_context:
  viewer: C-GL-USER
  role_tags:
    - authenticated
    - developer
surfaces:
  - ref: EP-GL-GQL-WORKSPACE-CREATE
assumptions:
  invariants:
    - INV-GL-WORKSPACE-CREATE-AUTHORIZED
    - INV-GL-WORKSPACE-AGENT-NAMESPACE-MATCH
    - INV-GL-DEVFILE-SOURCE-BOUND-TO-REPO-REF
status: DRAFT
---

