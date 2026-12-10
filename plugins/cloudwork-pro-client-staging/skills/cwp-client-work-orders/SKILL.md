---
name: cwp-client-work-orders
description: >-
  Your company's Cloudwork|PRO work orders (jobs): find and read them, create drafts (from scratch or
  from a template), schedule and price them, publish, put on hold, approve or cancel with a preview,
  answer a technician's request for more money, rate the technician, add notes and move jobs between
  projects and groups. Use with the cwp-client skill whenever the user talks about jobs, work orders,
  visits, scheduling, approving, cancelling or the technician on a job.
---

# Work orders

Follow the rules in **cwp-client** (start with `get_my_context`, preview then wait for yes).

## Reading

- `list_work_orders`: newest first. Filter by `status`, by `display_id` (the number people quote), by
  a date range (`dateType` such as `created_date`, `dateRange`, custom `startDate`/`endDate`), or by any
  field with `filterBy`, e.g. `{"additional_funds.status":"not_responded"}` for open requests for more money.
- `get_work_order`: status, schedule, site, contacts, pricing, tasks, documents (names), time on site,
  status history. A work order cancelled with a fee reads `approved` (or `needs_approval`) with
  `cancelation.is_canceled: true`.
- The assigned technician is `{ _id, name, phone }`. Other technicians appear by name only. Never look
  for a technician's email, address or other details; they are not shared.
- `get_work_order_history` lists what changed and who changed it.

## Creating a draft

1. `create_work_order` with a project, a site and its contacts (from `get_site`, `list_contacts` or a
   colleague from `list_users`; an old site contact whose `_id` is not a 24-character id can't be used, so
   offer another), a name and a description; or `create_work_order_from_template` with a complete template, the site and
   contacts. A draft with a rate is priced as it is created.
2. `update_work_order`: work types (`list_work_types`, preferring the project's own), `service_type`,
   the schedule on the site's clock (`start_date_start`, `start_time_start`, an end time for a window,
   `estimated_completion_time` HH:MM) and `payments` in one piece (`rate_type`, `initial_rate` and both
   initial allowances; 0 is fine). The response and `get_work_order` show the new total.
3. When it shows `ready_to_be_published: true`, it can be published.

Help set a rate with `get_pricing_insight` (what technicians are paid nearby for a work type) and
`calculate_work_order_price` (what a rate costs the company with fees and tax). `copy_work_order` copies
a published work order into a new draft; edit a draft directly instead of copying it.
`save_work_order_as_template` keeps a work order as a template. Templates hold no schedule, and the
name and description keep the original's wording: after `create_work_order_from_template`, set the
schedule and `estimated_completion_time`, and fix any address in the name or description.

## Publishing and payment

- `publish_work_order` sends a draft to the marketplace: nearby technicians are notified. Show the user
  the job and its total and publish only after they say yes. Choosing technicians is done in the web app.
- `set_work_order_payment_method` picks which saved method pays one work order (from
  `list_payment_methods`). If `get_billing_summary` shows batch billing, work orders are paid by the
  batch invoice instead: say so rather than offering it.

## Status

`change_work_order_status` makes the client's moves: back to `draft`, `on_hold`, `scheduled` (send back
to the technician), `tech_on_site` / `tech_off_site` at a `track_date`, `incomplete`. A work order on hold
returns to `draft` when it has no technician, or to `scheduled` when one is assigned. The API refuses
moves its rules do not allow; say why.

- **Approve:** `preview_approve_work_order` shows the charge and any pre-funds applied; wait for yes;
  `approve_work_order` with the token.
- **Cancel:** `preview_cancel_work_order` needs a `category` and `sub_category` (ask the user for the
  real reason; it can change the fee) and shows the fee, even $0; wait for yes; `cancel_work_order`.
  A cancel cannot be undone.

## While the job runs

- Requests for more money: find open ones with `list_work_orders` and
  `filterBy {"additional_funds.status":"not_responded"}`, then `list_additional_funds` per work order.
  `decide_additional_funds` approves or denies one: tell the user the amount and that an approved
  request is added to what approval charges, and wait for yes.
- Time logs are read in `get_work_order`; only Cloudwork|PRO support corrects them.
- Notes: `add_note`, `list_work_order_notes`, `update_note`; delete with `preview_delete_note`, then
  `delete_note` after yes.

## After the job: rating the technician

`rate_technician` with the work order and `tech_id` = the assigned technician's `_id` from
`get_work_order`: quality of work, following instructions and communication (0 to 5), and two yes/no
answers. Only for approved work orders, within 7 days of approval; rating again replaces the earlier
one. Not for Client Accounting or PM Pro work orders. `get_technician_rating` reads it back.

## Projects, customers and groups

- A work order's **customer** comes from its **project**. To put jobs under a customer, use (or
  create with `create_project` and `customer_id`) a project for that customer and move the jobs into it
  with `update_work_order` `project_id`. Moving a job to a project without a customer clears its
  customer. Changing a project's `customer_id` changes every open job in it, so say how many first.
- `move_project_resources` moves everything from one project to another (preview first).
- Groups (Enterprise): `set_work_order_group` puts one work order in a group, or out with `group_id` null.
</content>
</invoke>
