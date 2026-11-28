---
id: I-GL-TAGS-FEED-SERIALIZE-AUTHOR-001
name: Serialize Tag Author In Feed
from_concept: C-GL-TAG
to_concept: C-GL-TAGS-FEED
action: READ
entry_points:
  - EP-GL-INTERNAL-TAGS-FEED-SERIALIZE
data_flow:
  - mode: READ
    concept: C-GL-TAG
    attribute: author_email
    notes: Read author email only for visibility policy check.
  - mode: CREATE
    concept: C-GL-TAGS-FEED
    attribute: include_author_email
    notes: Include author email only when viewer has visibility rights.
key_transformations:
  - type: CREATE
    description: >
      Author email conditionally included in feed output based on a per-viewer
      visibility policy check; the visibility decision determines field presence
      before any author data is written to the serialized output.
pre_invariants:
  - INV-GL-FEED-FIELD-DISCLOSURE-AUTHORIZED
post_invariants:
  - INV-GL-FEED-FIELD-DISCLOSURE-AUTHORIZED
error_responses:
  - code: 403
    condition: Viewer lacks visibility for author email
    response_body: Author email redacted by privacy policy
    related_invariant: INV-GL-FEED-FIELD-DISCLOSURE-AUTHORIZED
status: ACTIVE
description: >
  Feed serialization boundary that enforces per-viewer email visibility for tag
  author identity fields.
---
