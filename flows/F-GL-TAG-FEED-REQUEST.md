---
id: F-GL-TAG-FEED-REQUEST
name: Tag Feed Request to RSS Generation
actor: C-GL-USER
goal: >
  Deliver a project tags/releases RSS or Atom feed to a requesting user
  while enforcing project visibility, feed token validity, and per-author
  email privacy.
trigger:
  type: api_call
  description: "User or feed consumer requests a project tags/releases feed URL"
preconditions:
  - type: invariant
    invariant: INV-GL-PROJECT-VISIBLE
    description: Project must be accessible to the requester (public or authenticated).
  - type: invariant
    invariant: INV-GL-FEED-TOKEN-VALID
    description: Feed token, if supplied, must be valid and not revoked.
steps:
  - order: 1
    actor: C-GL-USER
    interaction: I-GL-TAG-FEED-REQUEST-001
    purpose: >
      Validate project visibility, optional feed token, and requester
      authentication context; gate feed generation.
    post:
      - INV-GL-PROJECT-VISIBLE
      - INV-GL-FEED-TOKEN-VALID
  - order: 2
    actor: C-GL-RSS-FEED
    interaction: I-GL-RSS-GENERATE-001
    purpose: >
      Generate the RSS/Atom XML from tag entries with per-author privacy
      filtering applied before any author field is written to output.
    pre:
      - INV-GL-FEED-SOURCE-VISIBLE
    post:
      - INV-GL-FEED-RESPECTS-PRIVACY
      - INV-GL-FEED-XML-ESCAPE
postconditions:
  - type: invariant
    invariant: INV-GL-FEED-RESPECTS-PRIVACY
    description: No author email appears in feed output without visibility authorization.
  - type: invariant
    invariant: INV-GL-FEED-NO-PRIVATE-DATA
    description: Feed response contains no private project or user data.
status: ACTIVE
---
