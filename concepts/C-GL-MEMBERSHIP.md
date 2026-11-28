---
id: C-GL-MEMBERSHIP
name: Project/Group Membership
status: ACTIVE
version: 1.0.0
archetype: Relationship/Authorization
promise: A Membership represents the authorization relationship between a User and
  a Project or Group, defining the access level and permissions that govern what actions
  the user can perform within that scope.
attributes:
- name: membershipId
  type: string
  description: Unique identifier for the membership
  sensitive: false
- name: userId
  type: string
  description: User who has the membership
  sensitive: false
- name: scopeId
  type: string
  description: Project or Group this membership grants access to
  sensitive: false
- name: scopeType
  type: enum
  description: Type of scope
  sensitive: false
- name: accessLevel
  type: integer
  description: Permission level (Guest=10, Reporter=20, Developer=30, Maintainer=40,
    Owner=50)
  sensitive: false
- name: expiresAt
  type: timestamp
  description: When membership automatically expires (optional)
  sensitive: false
- name: source
  type: enum
  description: How membership was obtained
  sensitive: false
- name: inheritedFrom
  type: string
  description: groupId if membership is inherited
  sensitive: false
entry_points:
- EP-GL-MEMBER-API-APPROVE
- EP-GL-MEMBER-API-CHECK
- EP-GL-MEMBER-API-GRANT
- EP-GL-MEMBER-API-LIST
- EP-GL-MEMBER-API-REQUEST
- EP-GL-MEMBER-API-REVOKE
- EP-GL-MEMBER-API-UPDATE
- EP-GL-MEMBER-GROUP-GRANT
- EP-GL-MEMBERSHIP-API-READ
- EP-GL-MEMBERSHIP-INTERNAL-CHECK
- EP-GL-MEMBERSHIP-INTERNAL-VALID
---

## Atomicity
Atomic (single user-to-scope relationship)

## States
- name: active
  description: Membership is in effect
- name: expired
  description: Membership has passed expiresAt
- name: pending_approval
  description: Access request awaiting approval
- name: blocked
  description: Membership suspended by admin

## Security Investigation Candidates
- Privilege escalation by manipulating accessLevel during grant
- Self-elevation by modifying own membership
- Membership inheritance bypass in nested groups
- Expired membership still granting access (time-of-check issues)
- IDOR accessing resources across project boundaries
- Unauthorized membership grant by non-maintainer
- Orphaned permissions after membership revocation
- Group membership granting unintended project access
- Access check bypass in specific API endpoints
- Maintainer granting Owner level to self
- Pending membership leaking project information
- Shared project membership scope confusion

## Notes
Membership is the core authorization relationship in GitLab. CVE-2024-0456 involved bypassing merge request assignee restrictions in a cross-project fork topology: a non-member of the target project could mutate assignees on an upstream MR they authored from a fork. The root cause was scope confusion in assignee mutation authorization/validation, where target-project membership constraints were not consistently enforced on API update paths. Membership access levels form a strict hierarchy: Guest < Reporter < Developer < Maintainer < Owner. Each level includes all permissions of lower levels plus additional capabilities. Group memberships can be inherited by child projects, but the inherited level cannot exceed the group membership level. The source attribute tracks whether membership is direct (explicitly granted), inherited (from parent group), shared (via group sharing), or LDAP (from directory sync).
