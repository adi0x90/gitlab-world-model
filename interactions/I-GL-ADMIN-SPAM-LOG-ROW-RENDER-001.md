---
id: I-GL-ADMIN-SPAM-LOG-ROW-RENDER-001
name: Render Admin Spam Log Row
from_concept: C-GL-SPAM-LOG-ENTRY
to_concept: C-GL-SPAM-LOG-ENTRY
action: EXECUTE
entry_points:
  - EP-GL-INTERNAL-ADMIN-SPAM-LOG-RENDER
data_flow:
  - mode: READ
    concept: C-GL-SPAM-LOG-ENTRY
    attribute: username
    notes: Load attacker-controlled username from spam log record.
  - mode: CREATE
    concept: C-GL-SPAM-LOG-ENTRY
    attribute: rendered_row_html
    notes: Emit rendered HTML row only with context-aware encoding.
key_transformations:
  - type: CREATE
    description: >
      Attacker-controlled username field rendered as context-encoded HTML row;
      raw string is never written to output without encoding applied.
pre_invariants:
  - INV-GL-HTML-OUTPUT-CONTEXT-ENCODING-ENFORCED
post_invariants:
  - INV-GL-HTML-OUTPUT-CONTEXT-ENCODING-ENFORCED
error_responses:
  - code: 500
    condition: Encoding helper unavailable or bypassed
    response_body: Unable to safely render spam log row
    related_invariant: INV-GL-HTML-OUTPUT-CONTEXT-ENCODING-ENFORCED
status: ACTIVE
description: >
  Admin spam-log rendering path that must encode username and other untrusted
  fields before output.
---
