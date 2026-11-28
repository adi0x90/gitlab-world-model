---
id: C-GL-MERGE-REQUEST
name: Merge Request (Pull Request)
status: ACTIVE
version: 1.0.0
archetype: Workflow/Review
promise: A Merge Request represents a proposal to merge code changes from a source
  branch into a target branch, with assignment, review, and approval workflows controlling
  who can modify and merge the request. Assignment triggers notifications containing
  MR details, making assignee validation a trust boundary.
attributes:
- name: mr_id
  type: string
  description: Unique identifier for the merge request
  sensitive: false
- name: project_id
  type: string
  description: Target project where MR object is stored
  sensitive: false
- name: source_project_id
  type: string
  description: Project containing source branch/commits for the MR
  sensitive: false
- name: target_project_id
  type: string
  description: Project receiving the merge request (authorization boundary for assignee validation)
  sensitive: false
- name: author_id
  type: string
  description: User who created the MR
  sensitive: false
- name: assignees
  type: array
  description: Users assigned to review/work on MR
  sensitive: false
- name: reviewers
  type: array
  description: Users designated as reviewers
  sensitive: false
- name: status
  type: enum
  enum_values:
  - open
  - merged
  - closed
  - locked
  description: Current state of the MR
  sensitive: false
- name: title
  type: string
  description: MR title/summary
  sensitive: false
- name: source_branch
  type: string
  description: Branch containing changes
  sensitive: false
- name: target_branch
  type: string
  description: Branch to merge into (usually main/master)
  sensitive: false
- name: draft
  type: boolean
  description: Whether MR is in draft/WIP state
  sensitive: false
- name: assignee_id
  type: reference
  description: Primary user assigned to review/work on MR
  sensitive: false
- name: description
  type: string
  description: MR description (potentially sensitive)
  sensitive: true
invariants:
- INV-GL-MR-ASSIGNEE-IS-MEMBER
- INV-GL-MR-ASSIGNEE-HAS-ACCESS
- INV-GL-MR-ASSIGN-AUTHZ
- INV-GL-API-UI-PARITY
- INV-GL-ASSIGNEE-PROJECT-MEMBERSHIP-ENFORCED
entry_points:
- EP-GL-MR-API-APPROVE
- EP-GL-MR-API-CLOSE
- EP-GL-MR-API-CREATE
- EP-GL-MR-API-MERGE
- EP-GL-MR-API-READ
- EP-GL-MR-API-UPDATE
- EP-GL-MR-CLI-CREATE
- EP-GL-MR-CLI-UPDATE
- EP-GL-MR-GRAPHQL-ASSIGN
- EP-GL-MR-GRAPHQL-CREATE
- EP-GL-MR-GRAPHQL-READ
- EP-GL-MR-GRAPHQL-SET-ASSIGNEES
- EP-GL-MR-GRAPHQL-UPDATE
- EP-GL-MR-IMPORT-GITHUB
- EP-GL-MR-IMPORT-PROJECT
- EP-GL-MR-WEB-ASSIGN
- EP-GL-MR-WEB-CREATE
- EP-GL-MR-WEB-READ
- EP-GL-MR-WEB-SIDEBAR-ASSIGN
- EP-GL-MR-WEB-UPDATE
- EP-GL-INTERNAL-MR-UPDATE
---

## Atomicity
Composite (contains commits, diff, comments, approvals, assignees)

## States
- name: open
  description: Active and accepting changes
- name: merged
  description: Successfully merged to target
- name: closed
  description: Rejected without merging
- name: locked
  description: Frozen, no modifications allowed

## Security Investigation Candidates

### 1. Assignee Membership Constraint - CVE-2024-0456

**How we discover this constraint:**

```
Step 1: Observe UI Behavior
  - Open MR, click "Assign" in sidebar
  - Dropdown shows only project members
  - Cannot type arbitrary username

Step 2: Question the Restriction
  - Is this security or UX?
  - What if we could assign anyone?

Step 3: Trace Side Effects
  - Assigned user receives notification email
  - Email contains: MR title, description, project name, branch names
  - If project is private → information disclosure to non-member

Step 4: Check All Surfaces
  - Web UI: Dropdown restricts to members ✓
  - REST API: Accepts assignee_id parameter - validate?
  - GraphQL: Accepts assigneeIds - validate?
  - CLI: Uses API - inherits behavior
  - Import: Creates MRs with assignees - validate?

Step 5: Formalize as Invariant
  INV-GL-MR-ASSIGNEE-IS-MEMBER:
    FORALL mr: C-GL-MERGE-REQUEST.
      FORALL user: C-GL-USER.
        ASSIGN(user, mr) IMPLIES P-GL-IS-PROJECT-MEMBER(user, mr.project_id)
```

### 2. Reviewer Membership Constraint
Same analysis as assignee - reviewers also receive notification with MR context.

### 3. Unauthorized Merge Request Access
IDOR accessing/modifying MRs from other projects via manipulated project_id/mr_iid.

### 4. Approval Bypass
Race conditions or state manipulation to merge without required approvals.

### 5. Draft Bypass
Mechanisms to merge draft MRs that should require explicit "ready" status.

### 6. Notification Information Disclosure
Beyond assignee, other notification triggers may disclose MR details to unauthorized users.

- Unauthorized assignee modification bypassing project membership checks
- Adding users to assignees[] who lack project access (information disclosure)
- Bypassing merge approval requirements via race conditions
- Merging MR without required approvals by manipulating status
- IDOR accessing/modifying MRs from other projects
- Privilege escalation by assigning admin users to trigger notifications
- Information disclosure by adding external users as reviewers
- Status manipulation to reopen merged MRs and alter history
- Draft bypass to merge incomplete changes

## Notes

CVE-2024-0456 specifically exploited the gap between:
- **UI behavior**: Dropdown restricts choices to project members (UX convenience)
- **API behavior**: Accepts any valid user_id (no membership validation)

The reproduced exploit path is cross-project: MR authored from fork
(`source_project_id`) into upstream (`target_project_id`) by an actor who is not
a member of target project. Assignee validation must bind to target-project
membership regardless of source-project author permissions.

The UI restriction created a FALSE sense of security. Attackers bypass UI by calling API directly.

**Key lesson**: UI restrictions are NEVER security controls. Backend validation is required on ALL surfaces.

Merge Requests are critical workflow concepts that gate code changes entering main
branches. CVE-2024-0456 specifically involved bypassing restrictions on who could be
added to the assignees[] array, allowing unauthorized users to be assigned to MRs they
shouldn't have access to. This is both a privilege escalation (gaining visibility) and
information disclosure (seeing MR details) issue. The assignees[] and reviewers[] arrays
are trust boundaries - membership should be restricted to users with appropriate project
access levels. Assignment triggers notifications and grants visibility to MR content,
making improper assignment a security boundary violation.
