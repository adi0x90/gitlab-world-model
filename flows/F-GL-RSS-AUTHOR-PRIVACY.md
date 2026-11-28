---
id: F-GL-RSS-AUTHOR-PRIVACY
name: RSS Feed Author Email Privacy Enforcement
actor: C-GL-RSS-FEED
goal: >
  Ensure every author email field in a generated RSS/Atom feed is gated by
  a per-viewer visibility check before inclusion in serialized output.
trigger:
  type: system_event
  description: RSS feed generation reaches per-entry author serialization step.
preconditions:
  - type: invariant
    invariant: INV-GL-FEED-SOURCE-VISIBLE
    description: Feed source access has already been authorized (upstream gate).
  - type: invariant
    invariant: INV-GL-FEED-RESPECTS-PRIVACY
    description: Privacy policy must be enforced before any author field is emitted.
steps:
  - order: 1
    actor: C-GL-RSS-FEED
    interaction: I-GL-TAGS-FEED-SERIALIZE-AUTHOR-001
    purpose: >
      Apply per-viewer email visibility policy to each feed entry author;
      include the email field only when the viewer has visibility rights.
    pre:
      - INV-GL-FEED-FIELD-DISCLOSURE-AUTHORIZED
    post:
      - INV-GL-FEED-FIELD-DISCLOSURE-AUTHORIZED
  - order: 2
    actor: C-GL-RSS-FEED
    interaction: I-GL-EMAIL-SERIALIZE-001
    purpose: >
      Serialize the email field (if authorized) into the XML author element;
      omit entirely for authors with private email settings.
    pre:
      - INV-GL-FEED-FIELD-DISCLOSURE-AUTHORIZED
    post:
      - INV-GL-FEED-AUTHOR-PRIVACY
postconditions:
  - type: invariant
    invariant: INV-GL-FEED-AUTHOR-PRIVACY
    description: No author email is disclosed without explicit per-viewer authorization.
  - type: invariant
    invariant: INV-GL-FEED-NO-PRIVATE-DATA
    description: Serialized feed output contains no private author data.
status: ACTIVE
---

## Security Notes

This flow is the per-author privacy gate within feed generation. The two steps
must execute in order for every feed entry: visibility check (step 1) must
precede serialization (step 2). An implementation that serializes first and
checks visibility second — or that checks once at feed level rather than per
entry — bypasses this gate and allows email disclosure.
