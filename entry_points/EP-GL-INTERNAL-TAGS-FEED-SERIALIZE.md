---
id: EP-GL-INTERNAL-TAGS-FEED-SERIALIZE
title: Internal Tags Feed Serialization
owner_concept: C-GL-TAGS-FEED
method: Event
path: Projects::TagsController#index.atom
action: READ
auth_required: false
parameters:
  - name: project_id
    type: string
    required: true
  - name: current_user_id
    type: string
    required: false
attacker_controlled_inputs:
  - project_id
governed_by_invariants:
  - INV-GL-FEED-FIELD-DISCLOSURE-AUTHORIZED
status: ACTIVE
---
