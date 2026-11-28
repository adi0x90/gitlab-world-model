---
id: F-GL-ISSUE-COMMENT
name: Comment on Issue or Merge Request with Markdown Rendering
actor: C-GL-USER
goal: >
  Allow an authorized project member to post a comment on an issue or merge
  request, with the Markdown body sanitized and rendered as safe HTML before
  display to all viewers.
trigger:
  type: user_action
  description: Project member submits a comment form on an issue or MR page.
preconditions:
  - type: invariant
    invariant: INV-GL-USER-AUTHENTICATED
    description: Actor holds a valid authenticated session with at least Guest access.
steps:
  - order: 1
    actor: C-GL-USER
    interaction: I-GL-NOTE-CREATE-001
    purpose: >
      Verify the actor has access to the noteable object and persist the note
      with its raw Markdown body.
    pre:
      - INV-GL-USER-AUTHENTICATED
    post:
      - INV-GL-NOTE-CREATED
  - order: 2
    actor: C-GL-USER
    interaction: I-GL-MARKDOWN-RENDER-001
    purpose: >
      Render the note body Markdown to sanitized HTML for display; GFM mentions
      and references resolved server-side.
    pre:
      - INV-GL-PARSER-RESOURCE-BOUND
      - INV-GL-NOTE-CREATED
    post:
      - INV-GL-HTML-OUTPUT-CONTEXT-ENCODING-ENFORCED
      - INV-GL-RENDER-NO-SCRIPT
postconditions:
  - type: invariant
    invariant: INV-GL-HTML-OUTPUT-CONTEXT-ENCODING-ENFORCED
    description: Note body rendered as sanitized HTML for all viewers.
status: ACTIVE
---
