---
id: EP-GL-INTERNAL-ADMIN-SPAM-LOG-RENDER
title: Internal Admin Spam Log Render
owner_concept: C-GL-SPAM-LOG-ENTRY
method: Event
path: Admin::SpamLogsController#index
action: READ
auth_required: true
parameters:
  - name: admin_user_id
    type: string
    required: true
  - name: page
    type: integer
    required: false
attacker_controlled_inputs:
  - username
  - user_agent
governed_by_invariants:
  - INV-GL-HTML-OUTPUT-CONTEXT-ENCODING-ENFORCED
status: ACTIVE
---
