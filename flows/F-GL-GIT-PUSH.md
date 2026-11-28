---
id: F-GL-GIT-PUSH
name: Git Push with Authentication and Ref Update
actor: C-GL-USER
goal: >
  Allow an authenticated developer to push commits to a repository, with
  explicit credential/key authentication and push authorization enforced
  before any repository state is modified.
trigger:
  type: user_action
  description: Developer runs `git push` over HTTPS or SSH against a GitLab repository.
preconditions:
  - type: invariant
    invariant: INV-GL-USER-AUTHENTICATED
    description: Actor has credentials that can be verified (PAT, password, SSH key, deploy token).
steps:
  - order: 1
    actor: C-GL-USER
    interaction: I-GL-GIT-AUTH-001
    purpose: >
      Verify the Git client's credentials and confirm the authenticated identity
      holds at least Developer access to push to the target repository.
    pre:
      - INV-GL-USER-AUTHENTICATED
    post:
      - INV-GL-GIT-CLIENT-AUTHORIZED
  - order: 2
    actor: C-GL-USER
    interaction: I-GL-GIT-PUSH-001
    purpose: >
      Receive the Git pack-file, validate protected branch rules and hook results,
      and update repository refs if all checks pass.
    pre:
      - INV-GL-GIT-CLIENT-AUTHORIZED
    post:
      - INV-GL-REPO-PUSH-COMMITTED
postconditions:
  - type: invariant
    invariant: INV-GL-REPO-PUSH-COMMITTED
    description: Repository refs updated; new git objects written to the object store.
  - type: custom
    description: Protected branch rules and pre-receive hooks enforced before any ref update.
status: ACTIVE
---
