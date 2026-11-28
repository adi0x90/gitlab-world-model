---
id: PRJ-GL-WORKSPACE-PROVISION-ATTACKER-001
title: Workspace Provisioning (Attacker via Devfile Poisoning)
viewer_context:
  viewer: C-GL-USER
  role_tags:
  - authenticated
  - developer
  - repository_writer
surfaces:
- ref: EP-GL-WORKSPACE-API-CREATE
status: DRAFT
assumptions:
  invariants:
  - INV-GL-DEVFILE-REGISTRY-SOURCE-AUTHORIZED
  - INV-GL-DEVFILE-PARSER-CONSISTENCY-ENFORCED
  - INV-GL-ARCHIVE-ENTRY-BOUNDARY-ENFORCED
  - INV-GL-ARCHIVE-EXTRACTION-BOUNDARY-ENFORCED
  - INV-GL-WORKSPACE-BOUNDARY
---

## Viewer Context

- viewer: C-GL-USER (authenticated, Developer role)
- role_tags: [authenticated, developer, repository_writer]
- capability: Can push files to project repositories (including .devfile.yaml)

## Surfaces (Exposure Maps)

- [[EP-GL-WORKSPACE-API-CREATE]] — The attacker triggers workspace creation

## Tangible Access Locations

```yaml
tangible_locations:
  - ep_ref: EP-GL-WORKSPACE-API-CREATE
    kind: api_url
    web_url_template: "https://{host}/api/v4/workspaces"
    example_urls:
      - "https://gitlab.com/api/v4/workspaces"

  - kind: git_push
    description: "Attacker pushes malicious .devfile.yaml to project"
    example_commands:
      - "git push origin main  # with .devfile.yaml containing malicious registryUrl"
```

## Attacker Controls

| Input | How Controlled | Concept | Attribute |
|-------|---------------|---------|-----------|
| `.devfile.yaml` content | Push to repository | C-GL-DEVFILE | registry_url, parent_id |
| Registry URL | Via devfile | C-GL-DEVFILE-REGISTRY | registry_url |
| Registry response | Attacker's server | C-GL-DEVFILE-REGISTRY | stacks |
| Archive content | Attacker's server | C-GL-ARCHIVE | entry_paths, content |
| Archive entry paths | Crafted tar file | C-GL-ARCHIVE | entry_paths |

## Required Invariants (SSOT)

- INV-GL-DEVFILE-REGISTRY-SOURCE-AUTHORIZED — Registry URL must be allowlisted
- INV-GL-DEVFILE-PARSER-CONSISTENCY-ENFORCED — YAML parsing must be consistent
- INV-GL-ARCHIVE-ENTRY-BOUNDARY-ENFORCED — Archive entries must not contain traversal
- INV-GL-ARCHIVE-EXTRACTION-BOUNDARY-ENFORCED — All extracted files within workspace root
- INV-GL-WORKSPACE-BOUNDARY — Final boundary assertion

## Vulnerability Mapping

- **CVE-2024-0402**: Supply chain path traversal via devfile registry archive.
  Attacker poisons `.devfile.yaml` → malicious registry → crafted tar archive →
  path traversal entries escape workspace boundary → arbitrary file write → RCE.

## Attack Narrative (Attacker's Perspective)

1. I have Developer access to a project on the target GitLab instance
2. I set up a minimal HTTP server hosting a devfile registry with a poisoned tar
3. I push a `.devfile.yaml` to the project pointing to my registry
4. I call `POST /api/v4/workspaces` to create a workspace for that project
5. GitLab reads my devfile, contacts my registry, downloads my tar archive
6. GitLab extracts my tar — the entry paths escape the workspace boundary
7. My SSH key is written to `/var/opt/gitlab/.ssh/authorized_keys`
8. I SSH into the GitLab server as the `git` user — I have shell access

## Access Control Required

| Requirement | Level | Notes |
|-------------|-------|-------|
| Authentication | Required | Must be a valid GitLab user |
| Project role | Developer+ | Need push access to any project |
| Feature flag | Workspaces enabled | GitLab EE with Workspaces feature |
| Network | Outbound HTTP | Server must reach attacker's registry |
