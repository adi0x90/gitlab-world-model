---
id: C-GL-REPOSITORY
name: Git Repository
status: ACTIVE
version: 1.0.0
archetype: Container/Storage
promise: A Repository is the Git version control storage layer within a Project, containing
  commits, branches, tags, and file history with access controls inherited from the
  parent Project.
attributes:
- name: repositoryId
  type: string
  description: Unique identifier for the repository
  sensitive: false
- name: projectId
  type: string
  description: Parent project this repository belongs to
  sensitive: false
- name: defaultBranch
  type: string
  description: Primary branch name (main, master)
  sensitive: false
- name: size
  type: integer
  description: Total repository size in bytes
  sensitive: false
- name: commitCount
  type: integer
  description: Number of commits in repository
  sensitive: false
- name: protectedBranches
  type: array
  description: Branches with push restrictions
  sensitive: false
- name: lfsEnabled
  type: boolean
  description: Whether Git LFS is enabled
  sensitive: false
- name: emptyRepo
  type: boolean
  description: Whether repository has any commits
  sensitive: false
entry_points:
- EP-GL-REPO-API-BRANCH-CREATE
- EP-GL-REPO-API-BRANCH-DELETE
- EP-GL-REPO-API-CLONE
- EP-GL-REPO-API-COMMIT-READ
- EP-GL-REPO-API-COMPARE
- EP-GL-REPO-API-PUSH
- EP-GL-REPO-API-TAG-CREATE
- EP-GL-REPO-API-TAG-DELETE
---

## Atomicity
Composite (contains commits, branches, tags, blobs, trees)

## States
- name: active
  description: Normal operational state
- name: archived
  description: Read-only state
- name: importing
  description: Being imported from external source
- name: migrating
  description: Being moved between storage backends

## Security Investigation Candidates
- Unauthorized repository access bypassing project visibility
- Force push to protected branches bypassing rules
- Branch/tag deletion without proper permissions
- Information disclosure from private repository via public forks
- Git protocol vulnerabilities (CVE patterns in git-upload-pack)
- Path traversal via malformed refs or object names
- Denial of service via extremely large pushes
- Repository corruption via concurrent conflicting operations
- Commit signature verification bypass
- LFS object access without proper authentication
- Sensitive data exposure in commit history or reflog

## Notes
Repository is the Git storage layer distinct from Project (which is the GitLab container). While Project handles members, settings, and features, Repository handles the actual Git objects (commits, trees, blobs). CVE-2023-6159 affected files stored in the Repository that were rendered by the Blob Viewer - the attack surface is the file content within commits. Access control flows from Project to Repository: if a user cannot access the Project, they cannot access the Repository. However, forks create new Projects with their own access controls but initially share Git objects with the parent, creating complex security boundaries. Protected branches enforce rules like "require merge request" or "require code review approval" before allowing push operations.
