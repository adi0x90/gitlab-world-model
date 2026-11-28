---
id: C-GL-ARCHIVE
name: Archive Artifact (Tar/OCI Layer)
status: ACTIVE
version: 1.0.0
promise: >
  An Archive contains filesystem entries to be extracted into a target directory,
  with every entry path validated against the target boundary so that no entry
  escapes the extraction root.
attributes:
- name: source_url
  type: string
  description: URL from which archive was fetched
  sensitive: true
- name: format
  type: enum
  enum_values:
  - tar
  - tar.gz
  - zip
  - oci_layer
  description: Archive format
  sensitive: false
- name: entry_paths
  type: array
  description: List of file paths contained within the archive
  sensitive: true
- name: extraction_root
  type: string
  description: Target directory for extraction
  sensitive: true
- name: total_size
  type: integer
  description: Uncompressed total size of all entries in bytes
  sensitive: false
- name: entry_count
  type: integer
  description: Number of entries in the archive
  sensitive: false
- name: checksum
  type: string
  description: Content hash for integrity verification
  sensitive: false
- name: contains_symlinks
  type: boolean
  description: Whether archive contains symbolic link entries
  sensitive: false
invariants:
- INV-GL-ARCHIVE-ENTRY-BOUNDARY-ENFORCED
- INV-GL-ARCHIVE-EXTRACTION-BOUNDARY-ENFORCED
- INV-GL-ARCHIVE-SIZE-BOUNDED
- INV-GL-PATH-TRAVERSAL-SEQUENCES-REJECTED
entry_points:
- EP-GL-WORKSPACE-API-CREATE
- EP-GL-MR-IMPORT-PROJECT
---

## Atomicity

Composite (contains multiple filesystem entries, each with a path and content)

## How It Works

An Archive is a container of filesystem entries (files, directories, symlinks)
fetched from an external source and extracted into a local directory. Archives
are used in multiple GitLab features: workspace provisioning (stack archives from
devfile registries) and project import (export.tar.gz uploaded by users).

Each archive entry has a path and content. During extraction, the system joins
each entry path with the `extraction_root` to determine the destination on the
filesystem. The `entry_paths` attribute is marked `sensitive: true` because
archive entries can contain arbitrary paths — including relative references,
absolute paths, and symbolic links — that must be validated before extraction.

The `extraction_root` is the target directory (typically the workspace's
`rootPath`). All extracted file paths must resolve to locations within this
directory after canonicalization.

Symlink entries (`contains_symlinks`) require special handling: a symlink
pointing outside the extraction root followed by a regular file entry targeting
that symlink can escape the boundary even if entry name validation passes.
Hardlink entries similarly require boundary validation.

Archive formats supported include tar, tar.gz (gzip-compressed tar), zip, and
OCI image layers. Each format has its own entry path encoding conventions that
must be handled consistently during validation.

## Security Investigation Candidates

- "Archive entry with path traversal sequences (../../) escaping extraction root"
- "Symlink entries pointing outside extraction root"
- "Hardlink entries creating references to sensitive files"
- "Absolute paths in archive entries bypassing relative path expectations"
- "Archive bomb (extreme decompression ratio causing resource exhaustion)"
- "TOCTOU between path validation and actual file extraction"
- "Race condition: concurrent extraction overwriting validated files"
- "Entry name encoding tricks (UTF-8 overlong encoding of path separators)"
- "Null byte injection in entry paths truncating boundary checks"
- "Mixed path separators (forward/backslash) on case-insensitive systems"
