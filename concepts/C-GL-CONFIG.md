---
id: C-GL-CONFIG
name: Application Configuration
status: ACTIVE
version: 1.0.0
archetype: Configuration/Settings
promise: >
  Instance-wide application settings managed by admins (SMTP, authentication
  providers, rate limits, feature flags). Misconfigured settings can disable
  security controls globally; all setting changes must be validated and written
  to the audit log. Access is restricted to the admin role at every entry point.
attributes:
- name: setting_key
  type: string
  description: Setting name
  sensitive: false
- name: setting_value
  type: string
  description: Setting value (type depends on setting; some values are sensitive)
  sensitive: true
- name: updated_at
  type: timestamp
  description: When the setting was last changed
  sensitive: false
- name: updated_by
  type: reference
  description: Admin user who last modified the setting
  sensitive: false
invariants:
- INV-GL-USER-AUTHENTICATED
- INV-GL-ADMIN-ACCESS-REQUIRED
entry_points:
- EP-GL-ADMIN-SETTINGS-API-UPDATE
- EP-GL-ADMIN-SETTINGS-WEB-UPDATE
---
