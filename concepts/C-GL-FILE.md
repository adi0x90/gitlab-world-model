---
id: C-GL-FILE
name: Repository File
status: ACTIVE
version: 1.0.0
promise: 'A File represents content stored in a Git repository, with access controlled
  by project visibility settings and file operations subject to path validation to
  prevent traversal attacks.

  '
attributes:
- name: path
  type: string
  description: File path relative to repository root
  sensitive: false
- name: content
  type: string
  description: Raw file content (often base64-encoded bytes)
  sensitive: false
- name: size
  type: integer
  description: File size in bytes
  sensitive: false
- name: blob_id
  type: string
  description: Git blob SHA identifier
  sensitive: false
- name: project_id
  type: string
  description: Project containing this file
  sensitive: false
- name: branch
  type: string
  description: Branch where file exists
  sensitive: false
- name: encoding
  type: enum
  enum_values:
  - text
  - base64
  description: Content encoding format
  sensitive: false
- name: fileId
  type: string
  description: Unique identifier for the file (blob SHA)
  sensitive: false
- name: projectId
  type: string
  description: Parent project containing this file
  sensitive: false
- name: commitSha
  type: string
  description: Git commit where this version exists
  sensitive: false
- name: mimeType
  type: string
  description: Content type (text/plain, image/png, etc.)
  sensitive: false
invariants:
- INV-GL-PATH-NO-TRAVERSAL
- INV-GL-PATH-CANONICAL
- INV-GL-BLOB-SIZE-LIMITED
entry_points:
- EP-GL-FILE-API-CREATE
- EP-GL-FILE-API-DELETE
- EP-GL-FILE-API-DIFF
- EP-GL-FILE-API-RAW
- EP-GL-FILE-API-READ
- EP-GL-FILE-API-UPDATE
- EP-GL-FILE-BLAME
- EP-GL-FILE-RAW-READ
- EP-GL-FILE-WEB-READ
---

## Atomicity
Atomic

## States
N/A (files are immutable blobs; changes create new versions)

## Security Investigation Candidates
- Path traversal reading files outside repository root (e.g., /etc/passwd)
- Accessing private repository files via direct blob ID
- Unauthorized file access across project boundaries
- Symlink attacks reading sensitive files on GitLab server filesystem
- Large file uploads causing denial of service
- Large file DoS via unbounded content processing
- Binary file exploits when rendering/previewing (image bombs, zip bombs)
- Accessing files from private/internal projects without authorization
- Accessing files from other branches without authorization
- Reading deleted/redacted file content from old commits
- Server-side request forgery via Git submodule URLs or LFS pointers

## Notes
Files in GitLab are Git blobs stored in the repository. CVE-2024-0402 involved path traversal where workspace operations could write files outside the intended repository directory. File access control is critical because repositories may contain secrets, credentials, or sensitive business logic. The render() entry point is particularly security-sensitive as it processes various file types (markdown, SVG, Jupyter notebooks) which may contain active content.

Files are the fundamental data units in GitLab repositories. Path validation is critical
to prevent traversal attacks. File content may be rendered (syntax highlighting, markdown)
which introduces additional attack surface for XSS and ReDoS (CVE-2023-6159).
