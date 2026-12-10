---
name: cwp-client-records
description: >-
  Your company's Cloudwork|PRO records around the work: sites and their contacts, projects, customers,
  contacts, checklist tasks, documents and photos, templates, bundles, work order groups and customer
  surveys. Use with the cwp-client skill when the user wants to look up, add, change, organise or remove
  any of these, or to send a survey and read the answers.
---

# Sites, projects, templates and other records

Follow the rules in **cwp-client**. Every delete is two steps: `preview_delete_*` shows what goes and
returns a token; wait for yes; then `delete_*` with the token. A delete refused because other records
still depend on it (a site with work orders, a project with work orders, a customer a project still
uses) changes nothing: say what blocks it. Client Accounting can read these records but not change them.

## Sites

`list_sites`, `get_site`. `create_site` needs a name, type, full address and at least one contact from
`list_contacts`; Cloudwork|PRO places the address on the map. `update_site` changes the name, type,
reference or address (a new address needs street, city, state, ZIP and country) and its **contacts**:
`contacts` replaces the whole list, so send everyone who should stay. A site always keeps at least one
contact.

## Contacts and customers

`list_contacts`, `get_contact`, `create_contact`, `update_contact`. A contact has a name and a phone.
Customers are the end clients the company works for: `list_customers`, `get_customer`,
`create_customer`, `update_customer`. A customer reaches work orders through a project (see
cwp-client-work-orders).

## Projects

`list_projects`, `get_project`, `create_project`, `update_project` (name and description are always
sent; send the current value to keep one), with an optional `customer_id`. A project with work orders
or templates can't be deleted; move them first with `preview_move_project_resources` then
`move_project_resources`.

## Tasks, notes and documents

- Tasks are the checklist on a work order: `list_tasks`, `get_task`, `create_task` (instruction,
  information, photo, file or signature), `update_task` (rename, reword, mark done; a signature task
  completes only with a signature).
- Notes: `list_notes`, `get_note`, `update_note` (adding one is `add_note` on a work order).
- Documents: `list_work_order_documents`, `get_document` (a link that expires), `rename_document`,
  and `preview_archive_document` then `archive_document`.

## Templates

`list_templates`, `list_project_templates`, `get_template`. `create_template` builds one; send
`status: template_complete` once it has a name, description, work types and the offer.
`update_template` changes it, `copy_template` copies a complete one into another project. Only complete
templates start work orders or can be copied.

## Bundles and groups (Enterprise)

- A bundle publishes several drafts together: `create_bundle` (2 to 100 drafts that are ready to publish
  and in no other bundle or group), `get_bundle` (its work orders and combined cost), `update_bundle`.
  Publishing, unpublishing, cancelling and deleting each have a `preview_*_bundle` step first.
- Groups label related work orders: `list_groups`, `get_group`, `create_group` (name and #RRGGBB
  color), `update_group`, `set_work_order_group` to add or remove a work order.

## Surveys

`list_survey_templates`, `get_survey_template`, `list_surveys`, `get_survey`, `create_survey` (a draft
on a work order), `update_survey`, `get_survey_responses`. Sending emails people: `preview_send_survey`
names the recipients; wait for yes; then `send_survey`. Suggest waiting until the visit is done before
asking how it went.
</content>
</invoke>
