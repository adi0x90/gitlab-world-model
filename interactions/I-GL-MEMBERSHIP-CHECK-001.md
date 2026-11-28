---
id: I-GL-MEMBERSHIP-CHECK-001
name: Project Verifies User Membership
from_concept: C-GL-PROJECT
to_concept: C-GL-MEMBERSHIP
action: READ
description: >
  The project queries the membership table to verify whether a user has access
  to the project and at what level. This is a critical authorization check used
  before granting access or assigning roles.
entry_points:
- EP-GL-MEMBERSHIP-INTERNAL-CHECK
- EP-GL-MEMBERSHIP-INTERNAL-VALID
- EP-GL-MEMBERSHIP-API-READ
data_flow:
- mode: READ
  concept: C-GL-MEMBERSHIP
  attribute: project_id
  notes: Resolve project scope for membership query.
- mode: READ
  concept: C-GL-MEMBERSHIP
  attribute: user_id
  notes: Target user to check membership for.
- mode: READ
  concept: C-GL-MEMBERSHIP
  attribute: access_level
  notes: Direct membership access level (Guest=10, Reporter=20, Developer=30, Maintainer=40, Owner=50).
- mode: READ
  concept: C-GL-MEMBERSHIP
  attribute: inherited_access_level
  notes: Access level inherited from parent group memberships.
- mode: READ
  concept: C-GL-MEMBERSHIP
  attribute: shared_access_level
  notes: Access level granted via project sharing.
- mode: READ
  concept: C-GL-MEMBERSHIP
  attribute: expires_at
  notes: Check for time-limited membership expiry.
trust:
  user_input:
    - "project_id from caller"
    - "user_id from caller"
    - "required_level from caller (optional)"
  validation_points:
    - "Membership evaluated across direct, inherited, and shared sources"
    - "Highest access level from all sources is returned"
    - "expires_at checked for time-limited memberships"
pre_invariants:
- INV-GL-PROJECT-EXISTS
- INV-GL-USER-EXISTS
post_invariants:
- INV-GL-MEMBERSHIP-ACCURATE
- INV-GL-MEMBERSHIP-INHERIT-MAX
- INV-GL-MEMBERSHIP-CACHE-VALID
error_responses:
- code: 404
  condition: Project or user does not exist
  response_body: "Resource not found"
  related_invariant: INV-GL-PROJECT-EXISTS
- code: 500
  condition: Membership cache is stale and refresh fails
  response_body: "Membership state could not be determined"
  related_invariant: INV-GL-MEMBERSHIP-CACHE-VALID
status: ACTIVE
---

## Security Notes

This interaction is the authorization primitive that MUST be called before
persisting any assignment or role change. Omitting this check on the API path
while the web UI enforces it creates an API-UI parity gap that allows
non-members to be assigned.

Key considerations:
1. **Membership inheritance**: User may be member via parent group, not direct membership
2. **Shared projects**: Group sharing grants can provide membership
3. **Cache invalidation**: Membership can change; caches must be invalidated on membership updates
4. **Access levels**: Guest (10) < Reporter (20) < Developer (30) < Maintainer (40) < Owner (50)
5. **Expired membership**: Check `expires_at` for time-limited memberships

Pattern: This check should be centralized in a policy class (ProjectPolicy) and called by all operations that require membership. Never implement ad-hoc membership checks in controllers.
