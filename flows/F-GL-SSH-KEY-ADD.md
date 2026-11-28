---
id: F-GL-SSH-KEY-ADD
name: SSH Public Key Validation and Registration
actor: C-GL-USER
goal: >
  Allow an authenticated user to register an SSH public key for Git-over-SSH
  authentication, with format validation and global fingerprint uniqueness
  enforced before storage.
trigger:
  type: user_action
  description: Authenticated user submits an SSH public key in SSH key settings.
preconditions:
  - type: invariant
    invariant: INV-GL-USER-AUTHENTICATED
    description: Actor holds a valid authenticated session.
steps:
  - order: 1
    actor: C-GL-USER
    interaction: I-GL-SSH-KEY-VALIDATE-001
    purpose: >
      Parse the submitted public key to verify format (RSA ≥2048 bits, ED25519,
      ECDSA), derive the fingerprint, and check that the fingerprint is not
      already registered on the instance.
    pre:
      - INV-GL-USER-AUTHENTICATED
    post:
      - INV-GL-SSH-KEY-FORMAT-VALID
  - order: 2
    actor: C-GL-USER
    interaction: I-GL-SSH-KEY-ADD-001
    purpose: >
      Persist the validated public key under the authenticated user's account;
      the key is immediately active for Git-over-SSH authentication.
    pre:
      - INV-GL-USER-AUTHENTICATED
      - INV-GL-SSH-KEY-FORMAT-VALID
    post:
      - INV-GL-SSH-KEY-STORED
postconditions:
  - type: invariant
    invariant: INV-GL-SSH-KEY-STORED
    description: Validated SSH public key stored and active for this user's Git authentication.
  - type: custom
    description: Fingerprint uniqueness guarantees no cross-account key reuse.
status: ACTIVE
---
