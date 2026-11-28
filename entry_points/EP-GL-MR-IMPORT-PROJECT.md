---
id: EP-GL-MR-IMPORT-PROJECT
title: MR Creation via Project Import
owner_concept: C-GL-MERGE-REQUEST
method: POST
path: /api/v4/projects/import
action: CREATE
auth_required: true
status: ACTIVE
tangible_locations:
- kind: api_url
  web_url_template: https://{host}/api/v4/projects/import
  example_urls:
  - https://gitlab.com/api/v4/projects/import
  notes: Requires multipart upload with export.tar.gz archive
attacker_controlled_inputs:
- export archive (attacker creates)
- merge_requests[].assignee_id
- merge_requests[].assignees[]
- merge_requests[].reviewers[]
governed_by_invariants:
- INV-GL-MR-ASSIGNEE-IS-MEMBER
- INV-GL-MR-REVIEWER-IS-MEMBER
- INV-GL-IMPORT-DATA-VALIDATED
description: Create MRs during project import
---

## Import File Structure

```
export.tar.gz
├── project.json
│   ├── merge_requests:
│   │   ├── - iid: 1
│   │   │   title: "Feature X"
│   │   │   assignee_id: 123    ← Attacker-controlled in JSON
│   │   │   assignees:
│   │   │     - id: 123
│   │   │     - id: 456         ← Could be non-members
│   │   │   ...
├── uploads/
└── ...
```

## Security Concerns

### 1. Import as Privilege Escalation Vector

- Attacker creates malicious export file
- Includes MR with non-member assignees
- Imports to target project
- Non-members receive notifications

### 2. User ID Mapping

- Export contains user IDs from source instance
- Import may map to different users on target
- Mapping logic could introduce vulnerabilities

### 3. Bypassing Normal Validation

- Import often has different code path than API
- Validation may be relaxed for "trusted" import data
- Attackers craft import files to exploit this

## Special Considerations

- Import should NOT trust assignee IDs from export
- Must re-validate membership in target project context
- Source project membership ≠ target project membership

## Attack Scenario

```
1. Attacker has access to TargetProject
2. Attacker creates LocalProject with MR
3. Attacker exports LocalProject
4. Attacker modifies export JSON:
   - Sets MR assignee_id to Victim (non-member of TargetProject)
5. Attacker imports modified archive to TargetProject
6. If import doesn't validate:
   - MR created with Victim as assignee
   - Victim receives notification about TargetProject MR
   - Information disclosure
```

## Comparison with Direct API

| Aspect | Direct API | Import |
|--------|-----------|--------|
| Code path | Well-tested | Often separate |
| Validation | Standard | May be relaxed |
| Trust assumption | Untrusted input | Sometimes "trusted" data |
| Attack surface | Known | Often overlooked |

## Audit Checklist

- [ ] Are assignee_ids validated against target project membership?
- [ ] Are reviewer_ids validated similarly?
- [ ] Does user ID mapping respect membership constraints?
- [ ] Are notifications suppressed during import or validated?
