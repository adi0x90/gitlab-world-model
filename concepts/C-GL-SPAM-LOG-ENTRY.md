---
id: C-GL-SPAM-LOG-ENTRY
name: Spam Log Entry
status: ACTIVE
version: 1.0.0
promise: >
  A spam log entry contains attacker-controlled user fields and must be rendered
  with context-appropriate output encoding in every admin view.
attributes:
  - name: entry_id
    type: uuid
    sensitive: false
  - name: username
    type: string
    sensitive: false
  - name: user_agent
    type: string
    sensitive: false
  - name: rendered_row_html
    type: string
    sensitive: true
entry_points:
  - EP-GL-INTERNAL-ADMIN-SPAM-LOG-RENDER
invariants:
  - INV-GL-HTML-OUTPUT-CONTEXT-ENCODING-ENFORCED
---
