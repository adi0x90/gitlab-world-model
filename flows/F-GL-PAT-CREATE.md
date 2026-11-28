---
id: F-GL-PAT-CREATE
name: Personal Access Token Creation with Password Re-Confirmation
actor: C-GL-USER
goal: >
  Allow an authenticated user to create a personal access token with bounded
  scopes, requiring password re-confirmation before issuance to prevent
  token creation via cross-site request forgery or session hijacking.
trigger:
  type: user_action
  description: Authenticated user submits the PAT creation form in profile/access-token settings.
preconditions:
  - type: invariant
    invariant: INV-GL-USER-AUTHENTICATED
    description: Actor holds a valid authenticated session.
steps:
  - order: 1
    actor: C-GL-USER
    interaction: I-GL-AUTHENTICATE-001
    purpose: >
      Re-confirm the user's password before issuing a new credential token;
      this limits the blast radius of a hijacked session that could otherwise
      persist access indefinitely via a PAT.
    pre:
      - INV-GL-USER-AUTHENTICATED
    post:
      - INV-GL-CREDENTIAL-VERIFIED
  - order: 2
    actor: C-GL-USER
    interaction: I-GL-PAT-CREATE-001
    purpose: >
      Validate token name, scopes, and expiry; generate a CSPRNG token value;
      store the hashed value; return plaintext to the user once.
    pre:
      - INV-GL-USER-AUTHENTICATED
      - INV-GL-CREDENTIAL-VERIFIED
    post:
      - INV-GL-PAT-SCOPE-BOUNDED
postconditions:
  - type: invariant
    invariant: INV-GL-PAT-SCOPE-BOUNDED
    description: Token scopes are a validated subset of the allowed scope list.
  - type: custom
    description: Plaintext token value returned exactly once; stored only as SHA256 hash.
status: ACTIVE
---
