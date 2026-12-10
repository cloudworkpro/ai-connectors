---
name: cwp-client-billing
description: >-
  Your company's Cloudwork|PRO billing, read only: what is owed, failed and pending payments, charges and
  which card paid them, batch invoices and their PDF or spreadsheet, pre-funds, subscription charges and
  saved payment methods. Use with the cwp-client skill when the user asks about money, invoices,
  payments, cards or pre-funds. Not for Client Staff.
---

# Billing (read only)

Follow the rules in **cwp-client**. Billing is read only for every company: paying, retrying a payment,
Pay Now and adding or changing saved payment methods (including the default) are done in the web app,
and no setting changes that. Client Staff can't see billing.

## At a glance

`get_billing_summary`: amount due, failed and pending payments, batch invoices, pre-funds and the
subscription. It also says whether the company is **batch billed** (work orders paid together by a batch
invoice rather than one by one).

## Details

- `list_transactions` / `get_transaction`: each charge or refund with amount, line items, tax, the card
  or bank account used (brand and last four), `billing_status` (paid, or invoiced for a batch) and what
  pre-funds covered. `processing_status` says whether the charge went through and `failure_reason` why
  not; `status` and `success` describe the authorization only.
- `list_pending_payments`: payments processing or failed, with the reason in plain words. Explain what
  the user must do; the retry itself is in the web app.
- `list_billing_activity`: every movement (work order charges, batch invoices, pre-fund top-ups and
  uses, subscription invoices).
- `list_batch_invoices`, `get_batch_invoice`, `get_batch_invoice_document` (PDF or xlsx link that expires).
- `list_subscription_charges`: the Enterprise subscription invoices.
- `list_payment_methods`: saved cards and bank accounts as brand and last four; an expired card is
  flagged, and `is_default` marks the default, which pays any work order without its own method. A
  batch invoice shows the method that pays it.

## Pre-funds

Pre-funds are money paid in advance that covers part of each work order (often the platform fee). On an
approved work order the stored total already leaves out what pre-funds paid, so a total can look a few
dollars short of labor plus fees: that difference is the pre-funds.

## What a job costs

`calculate_work_order_price` prices a rate with the company's fees, discount and tax at today's rates
before anything is saved. A work order keeps the rates of the day it was priced until its pay changes, so
for what a change would cost use the calculator with its `workorder_id`, not the stored processing rate; `preview_approve_work_order` shows the exact approval charge. Choosing which saved method pays one
work order is `set_work_order_payment_method` (see cwp-client-work-orders), except for batch-billed
companies.
</content>
</invoke>
