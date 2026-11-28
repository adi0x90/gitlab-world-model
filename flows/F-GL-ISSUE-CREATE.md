---
id: F-GL-ISSUE-CREATE
name: Issue Creation with Markdown Description Rendering
actor: C-GL-USER
goal: >
  Allow an authorized project member to create an issue, with the Markdown
  description sanitized and rendered as safe HTML for immediate display.
trigger:
  type: user_action
  description: Project member submits the issue creation form or API endpoint.
preconditions:
  - type: invariant
    invariant: INV-GL-USER-AUTHENTICATED
    description: Actor holds a valid authenticated session with at least Guest access.
steps:
  - order: 1
    actor: C-GL-USER
    interaction: I-GL-ISSUE-CREATE-001
    purpose: >
      Validate title, assignees (project members only), and metadata; persist
      the issue record with raw Markdown description.
    pre:
      - INV-GL-USER-AUTHENTICATED
    post:
      - INV-GL-ISSUE-CREATED
  - order: 2
    actor: C-GL-USER
    interaction: I-GL-MARKDOWN-RENDER-001
    purpose: >
      Render the stored Markdown description to sanitized HTML for display;
      strip disallowed tags and resolve GitLab Flavored Markdown references.
    pre:
      - INV-GL-PARSER-RESOURCE-BOUND
      - INV-GL-ISSUE-CREATED
    post:
      - INV-GL-HTML-OUTPUT-CONTEXT-ENCODING-ENFORCED
      - INV-GL-RENDER-NO-SCRIPT
postconditions:
  - type: invariant
    invariant: INV-GL-HTML-OUTPUT-CONTEXT-ENCODING-ENFORCED
    description: Issue description rendered as sanitized HTML; no unsanitized user content in output.
status: ACTIVE
---
