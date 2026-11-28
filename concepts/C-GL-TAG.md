---
id: C-GL-TAG
name: Git Tag/Release
status: ACTIVE
version: 1.0.0
archetype: Reference/Marker
promise: A Tag is a named reference to a specific commit in a Repository, optionally
  with release metadata (notes, assets), providing version markers that can be syndicated
  via feeds while respecting repository access controls.
attributes:
- name: tagId
  type: string
  description: Unique identifier for the tag
  sensitive: false
- name: repositoryId
  type: string
  description: Repository this tag belongs to
  sensitive: false
- name: name
  type: string
  description: Tag name (e.g., "v1.0.0", "release-2024")
  sensitive: false
- name: commitSha
  type: string
  description: SHA of the commit this tag points to
  sensitive: false
- name: message
  type: string
  description: Tag annotation message (for annotated tags)
  sensitive: false
- name: taggerId
  type: string
  description: userId who created the tag
  sensitive: false
- name: taggerEmail
  type: string
  description: Email of the person who created the tag
  sensitive: true
- name: isAnnotated
  type: boolean
  description: Whether tag has annotation (vs. lightweight)
  sensitive: false
- name: isProtected
  type: boolean
  description: Whether tag deletion is restricted
  sensitive: false
- name: releaseNotes
  type: string
  description: Markdown release notes
  sensitive: false
invariants:
- INV-GL-FEED-FIELD-DISCLOSURE-AUTHORIZED
entry_points:
- EP-GL-TAG-API-CREATE
- EP-GL-TAG-API-DELETE
- EP-GL-TAG-API-LIST
- EP-GL-TAG-API-READ
- EP-GL-TAG-API-RELEASE-CREATE
- EP-GL-TAG-API-RELEASE-UPDATE
- EP-GL-TAG-WEB-READ
- EP-GL-INTERNAL-TAGS-FEED-SERIALIZE
---

## Atomicity
Atomic (single reference point to a commit)

## States
- name: active
  description: Tag exists and points to commit
- name: deleted
  description: Tag has been removed

## Security Investigation Candidates
- Email disclosure via taggerEmail in API responses or feeds
- Private tag information leaked in public project forks
- Protected tag deletion bypass via API vs. UI inconsistency
- XSS in releaseNotes via insufficient markdown sanitization
- Path traversal in releaseAssets[] filenames
- Unauthorized access to release assets via direct URL
- Tag name injection affecting Git operations
- Information disclosure via tag enumeration on private repos
- Webhook payload containing private tag metadata
- Signature verification bypass on signed tags
- Release asset malware distribution

## Notes
Tag is the Git reference concept that marks specific commits as significant versions. Tags appear in RSS feeds (C-GL-TAGS-FEED, C-GL-RSS-FEED), making the taggerEmail attribute security-sensitive. CVE-2023-5612 exposed taggerEmail via the tags feed despite the creating user having private email visibility settings. The vulnerability occurred because feed generation pulled taggerEmail directly from the Git object without checking C-GL-USER.emailVisibility. Tags differ from branches in that they are immutable references - once created, a tag should always point to the same commit. Protected tags add an access control layer preventing accidental or malicious deletion of important version markers. Release metadata (notes, assets) extends tags with distribution capabilities, adding new attack surface for content injection and unauthorized file access.
