---
name: cwp-client-team
description: >-
  Your company's people and settings in Cloudwork|PRO: colleagues and their roles, inviting, disabling
  and editing users, approval limits, the company profile, your notification settings, connected
  integrations (such as QuickBooks), webhooks to your own systems, and what AI assistants did for the
  company. Use with the cwp-client skill when the user asks who has access, wants to add or change a
  colleague, change notifications or company details, or check an integration, a webhook or AI activity.
---

# Colleagues, company settings and integrations

Follow the rules in **cwp-client**.

## Colleagues

`list_users` and `get_user` show the company's users (technicians are never listed). `list_user_roles`
lists the roles the user may give. In plain words:

- **Account Owner / Client Admin**: everything, including billing and colleagues.
- **Client Staff**: creates and runs work orders; can have approval limits.
- **Client Accounting**: billing and reading work orders; doesn't create or change jobs.

Suggest the least access that does the job.

- **Invite:** `preview_invite_users` shows who gets an email and, on an Enterprise plan, the new seat
  count and price. Tell the user and wait for yes; if the price changed, preview again with
  `accept_new_price: true`. Then `invite_users`.
- **Disable or re-enable:** `preview_set_user_enabled`, wait for yes, then `set_user_enabled`.
- **Edit:** `update_user` changes roles (send the whole list), approval restrictions, name and phone.
  Approval restrictions apply to Client Staff only. Nobody changes their own roles here. Email,
  password and login are changed in the web app. Users are not deleted through the connector.

## Company and notifications

- `get_my_company`, `update_my_company` (name, email, phone, description, website, size, accounting
  contact; the address is changed in the web app).
- `get_my_notification_settings`, `update_my_notification_settings`: send only what changes and leave
  the rest, including the time zone, as it is.

## AI assistant activity and settings

`list_ai_activity` (owners and admins) lists every AI assistant request for the company, newest first,
with the result and, for a refusal, why. An operation ending in `.preview` is a preview that changed
nothing. The AI settings themselves are changed only by an Account Owner or Client Admin in the web app
under My Company > MCP; you cannot change them.

## Integrations

`list_integrations`, `list_integration_events` (failed ones with the reason), `get_integration_event_stats`.
Retrying is two steps: `preview_retry_integration_event` / `preview_retry_integration_events`, wait for
yes, then `retry_integration_event` / `retry_integration_events`. `pause_integration` and
`resume_integration` stop and restart a sync; say what that means before doing it.

## Webhooks to your own systems

`get_my_webhook_settings` shows where events are sent. `list_webhook_deliveries` filters by `status`:
`succeed`, `rejected` (failed, not retried), `wait_needed` (failed, will retry) or `started`; there is no
status called failed. Also by event `type` and `from`/`to` times. `get_webhook_delivery` shows your
endpoint's answer. Resending is `preview_resend_webhook_delivery`, wait for yes, then
`resend_webhook_delivery`. Changing the webhook endpoint is done in the web app.
</content>
</invoke>
