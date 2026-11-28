---
id: F-GL-BRANCH-CREATE
name: Branch Creation with Name Validation and Ref Write
actor: C-GL-USER
goal: >
  Allow an authorized developer to create a new Git branch, with branch name
  format validation enforced before the ref is written to prevent names that
  could cause filesystem or shell interpretation issues.
trigger:
  type: user_action
  description: Developer creates a new branch via API, web UI, or Git client.
preconditions:
  - type: invariant
    invariant: INV-GL-USER-AUTHENTICATED
    description: Actor holds a valid authenticated session with Developer+ access.
steps:
  - order: 1
    actor: C-GL-USER
    interaction: I-GL-REPO-REF-VALIDATE-001
    purpose: >
      Validate the proposed branch name against Git ref naming rules (no path
      traversal, null bytes, reserved names); verify the start ref resolves.
    pre:
      - INV-GL-USER-AUTHENTICATED
    post:
      - INV-GL-BRANCH-NAME-VALID
  - order: 2
    actor: C-GL-USER
    interaction: I-GL-BRANCH-CREATE-001
    purpose: >
      Write the new branch ref to the repository at the validated start commit;
      protected branch rules enforced.
    pre:
      - INV-GL-USER-AUTHENTICATED
      - INV-GL-BRANCH-NAME-VALID
    post:
      - INV-GL-BRANCH-EXISTS
postconditions:
  - type: invariant
    invariant: INV-GL-BRANCH-EXISTS
    description: New branch ref exists in the repository at the specified start commit.
status: ACTIVE
---
