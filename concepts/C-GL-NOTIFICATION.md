---
id: C-GL-NOTIFICATION
name: Notification Delivery
status: ACTIVE
version: 1.0.0
archetype: Communication/Side-Effect
promise: A Notification delivers information about a GitLab resource (merge request,
  issue, project events) to recipients over various channels, ensuring recipients
  are authorized and sensitive data is redacted consistently across all delivery paths.
attributes:
- name: notificationId
  type: string
  description: Unique identifier for the notification event
  sensitive: false
- name: resourceType
  type: enum
  description: The type of resource this notification is about
  sensitive: false
- name: resourceId
  type: string
  description: Identifier of the resource instance
  sensitive: false
- name: recipients
  type: array
  description: Users/identities targeted to receive the notification
  sensitive: true
- name: channel
  type: enum
  description: Delivery channel
  sensitive: false
- name: payload
  type: object
  description: Notification content (title, snippet, links, metadata)
  sensitive: true
- name: createdBy
  type: string
  description: User/system actor that triggered the notification
  sensitive: false
entry_points:
- EP-GL-NOTIFY-CREATE
- EP-GL-NOTIFY-DISPATCH
- EP-GL-NOTIFY-PREFERENCES
---

## Atomicity
Composite (resource context + recipient set + channel deliveries)

## States
- name: queued
  description: Notification created and awaiting dispatch
- name: suppressed
  description: Notification intentionally not sent (policy or user settings)
- name: sent
  description: Successfully delivered to channel/recipient
- name: failed
  description: Delivery attempted but failed
- name: retried
  description: Retried after failure

## Security Investigation Candidates
- Unauthorized recipients receive notification about private resources (info disclosure)
- Recipient authorization checks use "participant" logic without membership checks
- Payload includes private attributes (emails, internal links, tokens) despite privacy settings
- Channel-specific divergence: web UI enforces rules but email/push/webhook leaks
- Notification storms can be induced for DoS or harassment

## Notes
Notifications amplify both impact and blast radius: a small authorization bug (e.g., assigning a non-member to a merge request) can become immediate information disclosure if the notification system sends resource details to unauthorized recipients. CVE-2024-0456 highlights this amplification effect.
