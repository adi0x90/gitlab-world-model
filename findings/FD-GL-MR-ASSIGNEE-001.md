---
id: FD-GL-MR-ASSIGNEE-001
title: "Non-member fork-MR author can assign arbitrary users to upstream merge requests via API"
severity: MEDIUM
category: AUTHZ
summary: >
  A non-member attacker who authors a merge request from a fork into an upstream project
  can set arbitrary users as assignees on the upstream MR via REST API (assignee_ids,
  assignee_id) and GraphQL (mergeRequestSetAssignees). The authorization gate that should
  scope assignee mutations to target-project membership is absent in the fork-author context.
description: >
  GitLab CE 16.8.0 (and earlier, back to 14.0) allows a non-member user who has forked a
  public project and created a cross-project merge request to mutate the assignees field on
  the upstream (target) MR. The Web UI restricts the assignee dropdown to project members,
  but the API does not enforce the same membership check when the actor is a fork-MR author
  who is not a member of the target project.


  The attacker can assign any valid user ID (including administrators or users in unrelated
  projects) as assignees. This persisted state is visible to project members and may trigger
  notification emails to the assigned users, leaking MR metadata (title, description, diffs)
  to recipients who should not have access.


  Three API surfaces are affected:

  1. REST PUT with `assignee_ids` array

  2. REST PUT with deprecated `assignee_id` scalar

  3. GraphQL `mergeRequestSetAssignees` mutation


  The bypass is topology-specific: it only manifests when the actor is a **non-member fork
  author**. When a project member attempts to assign a non-member, the system correctly
  rejects or silently ignores the request (see E-GL-MR-ASSIGNEE-001-01/02/03 for
  negative-control evidence).

evidence:
  - type: exploration
    description: >
      Fresh fork-topology reproduction: non-member attacker (id 44) created cross-fork MR,
      then set root (id 1) as assignee via assignee_ids — accepted with 200, persisted.
      Also confirmed via deprecated assignee_id and GraphQL paths.
    reference: E-GL-MR-ASSIGNEE-001-05
  - type: exploration
    description: >
      Earlier fork-topology reproduction: non-member outsider (id 4) assigned arbitrary
      user (id 1) on upstream MR via assignee_ids and deprecated assignee_id — both accepted.
    reference: E-GL-MR-ASSIGNEE-001-04
  - type: exploration
    description: >
      Negative control (member-authored MR): project member attempting to assign non-member
      was silently rejected. Assignee remained unchanged. Demonstrates the bypass is
      topology-specific to fork authors.
    reference: E-GL-MR-ASSIGNEE-001-03
  - type: exploration
    description: >
      Negative control on CE 16.4.5 and 16.6.5: member-actor assignment of non-member
      was rejected on both versions.
    reference: E-GL-MR-ASSIGNEE-001-02

violated_invariants:
  - invariant: INV-GL-MR-ASSIGNEE-IS-MEMBER
    rule: "Merge request assignees must be members of the project."
    violation_details: >
      Non-member attacker assigned root (id 1) — who is not a member of the upstream
      project — as assignee on the upstream MR. The predicate P-GL-ASSIGNEES-ARE-PROJECT-MEMBERS
      was not evaluated on the API path for fork authors.
    evidence_ref: E-GL-MR-ASSIGNEE-001-05

  - invariant: INV-GL-MR-ASSIGN-AUTHZ
    rule: "Only users with assign permission can modify merge request assignees."
    violation_details: >
      Non-member fork author (no role in upstream project, not in members/all) successfully
      executed PUT assignee mutation returning 200. No authorization check on the actor's
      permission to modify assignees in the target-project scope.
    evidence_ref: E-GL-MR-ASSIGNEE-001-05

  - invariant: INV-GL-MR-ASSIGNEE-HAS-ACCESS
    rule: "Assignees must have at least read access to the merge request."
    violation_details: >
      Arbitrary users (including root, who is not explicitly a member of the upstream project)
      were set as assignees without any validation that the assignee can access the MR.
    evidence_ref: E-GL-MR-ASSIGNEE-001-05

  - invariant: INV-GL-API-UI-PARITY
    rule: "API enforces the same validations as UI."
    violation_details: >
      Web UI restricts assignee dropdown to project members (EP-GL-MR-WEB-SIDEBAR-ASSIGN).
      REST API and GraphQL accepted arbitrary user IDs from a non-member fork author context.
      The predicate P-GL-API-UI-SAME-AUTHZ is falsified for the assignee mutation operation
      in the fork-author topology.
    evidence_ref: E-GL-MR-ASSIGNEE-001-05

remediation:
  summary: >
    Add a membership check on the target project for the assignee user(s) at the service
    layer, regardless of which entry point or actor topology initiates the mutation.
    The fork-author MR write permission must not extend to assignee/reviewer/approver mutations.
  immediate_fix:
    description: >
      In the MR update service (I-GL-MR-UPDATE-ASSIGNEES-001), add a pre-mutation check
      that validates each proposed assignee is a member of the target project
      (P-GL-ASSIGNEES-ARE-PROJECT-MEMBERS). Return 400 with an explicit error message
      if any assignee fails the membership check.
    files:
      - "app/services/merge_requests/update_service.rb"
      - "app/services/merge_requests/create_service.rb"
      - "app/graphql/mutations/merge_requests/set_assignees.rb"
  systemic_fix:
    description: >
      Centralize assignee authorization in a single policy function that gates all assignee
      mutations (REST create, REST update, GraphQL set-assignees, import paths) through the
      same membership validation. Ensure the fork-author context does not receive blanket
      MR metadata write permissions — scope fork-author writes to title, description, and
      labels only, excluding assignee/reviewer/approver fields.
  testing:
    - "Add regression test: fork-author non-member PUT assignee_ids returns 400/403."
    - "Add regression test: fork-author non-member GraphQL mergeRequestSetAssignees returns error."
    - "Add regression test: fork-author non-member POST create MR with assignee_ids does not persist assignee."
    - "Add regression test: deprecated assignee_id parameter follows same enforcement."
    - "Verify negative control: project member assigning another member still succeeds."

traceability:
  scenario: S-GL-MR-ASSIGNEE-001
  explorations:
    - E-GL-MR-ASSIGNEE-001-05
    - E-GL-MR-ASSIGNEE-001-04
  negative_controls:
    - E-GL-MR-ASSIGNEE-001-01
    - E-GL-MR-ASSIGNEE-001-02
    - E-GL-MR-ASSIGNEE-001-03
  entry_points:
    - EP-GL-MR-API-UPDATE
    - EP-GL-MR-API-CREATE
    - EP-GL-MR-GRAPHQL-SET-ASSIGNEES
  interactions:
    - I-GL-ASSIGN-MR-001
    - I-GL-MR-ASSIGN-USER-001
    - I-GL-MR-UPDATE-ASSIGNEES-001
  flow: F-GL-MR-ASSIGNEE-UPDATE
  cve: CVE-2024-0456
  cvss: "4.3 Medium"
  affected_versions: "GitLab CE/EE 14.0 through 16.8.0"
  fix_version: "GitLab 16.8.1"

status: DRAFT
version: "0.1.0"
---

## Attack Surface Summary

| API Surface | Parameter | Vulnerable? | Evidence |
|---|---|---|---|
| REST PUT | `assignee_ids=[user_id]` | YES | E-005 step 1: 200, assignee persisted |
| REST PUT | `assignee_id=user_id` (deprecated) | YES | E-005 step 3: 200, assignee changed |
| GraphQL | `mergeRequestSetAssignees` | YES | E-005 step 4: no errors, assignee set |
| Web UI | Sidebar dropdown | NO (enforced) | Dropdown restricted to project members |

## Topology Sensitivity

The bypass is **not universal** — it requires a specific actor topology:

| Actor Context | Assigns Non-Member? | Evidence |
|---|---|---|
| Project member → non-member assignee | **Blocked** (silent ignore) | E-001, E-002, E-003 |
| Non-member fork author → arbitrary assignee | **Accepted** (bypass) | E-004, E-005 |

This topology sensitivity explains why the vulnerability went undetected in standard testing:
most MR assignment tests use project members as actors, which follows the happy path where
the authorization check (or its absence) is masked by the actor's existing permissions.

## Impact

- **Integrity**: Arbitrary users appear as assignees on upstream MRs they have no relationship to.
- **Confidentiality**: Notification emails triggered by assignment may disclose MR title, description, and diff context to unintended recipients.
- **Availability**: Low — no denial of service, but MR workflow confusion for project maintainers.
