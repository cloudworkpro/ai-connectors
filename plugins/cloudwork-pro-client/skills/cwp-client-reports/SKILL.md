---
name: cwp-client-reports
description: >-
  Reports, charts, dashboards and CSV exports of your company's Cloudwork|PRO data. Use with the
  cwp-client skill when the user asks how many, how much, which is busiest or costliest, wants a chart,
  a saved report, a dashboard, or a spreadsheet of work orders, charges or billing activity.
---

# Reports, dashboards and exports

Follow the rules in **cwp-client**.

## Answering a question with numbers

1. Look for a saved report first: `list_reports`, `get_report`, `get_report_data`.
2. Otherwise (Enterprise plans) ask the question in plain words with `create_report_query` and poll
   `get_report_query` until it finishes; each query counts against the company's AI report allowance.
   Say what you counted (e.g. by the month a job was approved, in which time zone).
3. Small questions can also be answered from `list_work_orders` with filters. Say if you only looked at
   part of the data.

Reports only ever cover the user's own company.

## Saving

- `create_ai_report` saves a finished query as a report (Enterprise); `update_ai_report` changes it.
- `list_dashboards`, `get_dashboard`, `get_dashboard_data`; `create_dashboard` and `update_dashboard`
  (send only what changes). Add or take off reports with update_dashboard's add and remove lists, which
  apply to the dashboard as it is now; the user may have changed it in the web app since you read it. Make a dashboard the user's **default only when they ask**: it replaces their
  current default.
- Show the user what will be saved (name, chart, dashboard) before saving. Scheduled report and
  dashboard emails are set up in the web app.

## Artifacts and live dashboards

- An artifact that calls the connector when it opens runs **as whoever opens it**, with their access and
  their fair-use limit (one call per panel per open). Prefer a snapshot with the data embedded unless the
  user wants live numbers, and say which one you built.
- Keep artifacts **read only**: reports and dashboards. Add a button or step that changes CloudWork Pro
  only when the user asks for that action in the artifact, never one that costs money, notifies people or
  deletes, and tell them anyone they share it with can run it as themselves.
- A snapshot shared with someone shows its embedded rows to them, CloudWork Pro login or not.

## Exports (CSV links that expire)

- `export_work_orders`: number, status, site, schedule, pay, fees, tax, total, `pre_funds_used`, time on
  site, technician name, group, project and batch. On an approved work order `total` already leaves out
  what pre-funds paid, so `total + pre_funds_used` is the full price. **At most 2,000 rows, newest
  first**: for more, export in parts by status or date range and tell the user.
- `export_transactions` and `export_billing_activity` (not for Client Staff): charges and refunds, and
  every billing movement, at most 10,000 rows.

Give the user the link and when it expires. You may not be able to open the file yourself; say so
rather than guessing what it contains.
</content>
</invoke>
