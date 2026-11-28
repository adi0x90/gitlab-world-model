---
id: F-GL-MR-REVIEW
name: Merge Request Review and Approval
actor: C-GL-USER
goal: >
  Allow an eligible reviewer to review the diff of a merge request and record
  their approval, enabling the MR to be merged once the required approval
  threshold is met.
trigger:
  type: user_action
  description: Eligible reviewer views the MR diff and submits an approval.
preconditions:
  - type: invariant
    invariant: INV-GL-USER-AUTHENTICATED
    description: Actor holds a valid authenticated session.
  - type: invariant
    invariant: INV-GL-REPO-READ-AUTHZ
    description: Actor has at least Reporter access to the project.
steps:
  - order: 1
    actor: C-GL-USER
    interaction: I-GL-MR-DIFF-READ-001
    purpose: >
      Retrieve and render the merge request diff between source and target
      branches; diff lines context-encoded before HTML display.
    pre:
      - INV-GL-USER-AUTHENTICATED
      - INV-GL-REPO-READ-AUTHZ
    post:
      - INV-GL-HTML-OUTPUT-CONTEXT-ENCODING-ENFORCED
  - order: 2
    actor: C-GL-USER
    interaction: I-GL-MR-APPROVE-001
    purpose: >
      Record the reviewer's approval; check eligibility against approval rules;
      transition MR to approved state if threshold is met.
    pre:
      - INV-GL-USER-AUTHENTICATED
      - INV-GL-MR-APPROVE-AUTHZ
    post:
      - INV-GL-MR-APPROVAL-THRESHOLD
postconditions:
  - type: invariant
    invariant: INV-GL-MR-APPROVAL-THRESHOLD
    description: Approval recorded; MR approval state reflects updated count.
  - type: custom
    description: Self-approval restriction enforced per project configuration.
status: ACTIVE
---
