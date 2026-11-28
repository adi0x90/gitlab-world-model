---
id: I-GL-FETCH-DEVFILE-001
name: Fetch Devfile From Project Repository
from_concept: C-GL-PROJECT
to_concept: C-GL-DEVFILE
action: READ
entry_points:
  - EP-GL-INTERNAL-DEVFILE-FETCH
data_flow:
  - mode: READ
    concept: C-GL-PROJECT
    attribute: repository_path
    notes: Read repository at devfile_ref and devfile_path.
  - mode: CREATE
    concept: C-GL-DEVFILE
    attribute: raw_yaml
    notes: Materialize raw devfile YAML for validation chain.
key_transformations:
  - type: CREATE
    description: >
      Repository blob at user-controlled ref and path materialized as raw YAML;
      the resulting raw_yaml is the untrusted input to the downstream validation
      and schema-check chain.
pre_invariants:
  - INV-GL-DEVFILE-SOURCE-BOUND-TO-REPO-REF
post_invariants:
  - INV-GL-DEVFILE-SCHEMA-VERSION-ENFORCED
error_responses:
  - code: 400
    condition: Devfile blob missing at requested ref/path
    response_body: Devfile could not be loaded from project
    related_invariant: INV-GL-DEVFILE-SOURCE-BOUND-TO-REPO-REF
  - code: 422
    condition: Devfile YAML parse failed
    response_body: Devfile YAML could not be parsed
    related_invariant: INV-GL-DEVFILE-SOURCE-BOUND-TO-REPO-REF
status: ACTIVE
description: >
  Loads devfile content from repository state selected by user-controlled ref and path.
---

