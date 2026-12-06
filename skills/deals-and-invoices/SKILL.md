---
name: deals-and-invoices
description: Check brand deals, deliverables and unpaid invoices in Synclify. Use when the person asks what deals are live, what is due, who owes them money, or wants to raise or chase an invoice.
---

# Brand deals and invoices

## Steps

1. For the deals, call `get_pipeline` (what is open and what it is worth) or `get_collaborations` (status, deliverables and dates), whichever answers the question.
2. Only when they asked what could go wrong, call `get_deal_risks`: late deliverables, dates that slipped, deals with no invoice.
3. For money owed, call `get_invoices` with `status: "outstanding"`.
4. To chase late invoices, call `preview_overdue_invoice_chase`. It says who would be emailed and what each email says, and sends nothing. Sending the chase emails is done in Synclify: say so in one line.
5. To raise a new invoice, confirm the client, the line items and the amount with them, then call `create_invoice`. It saves a draft, filled from the deal: the brand's billing details, PO and references, one line for the deliverables, and a milestone when they name one (`milestoneId`).
6. When the brand says how it wants to be invoiced (billing entity, GSTIN, PO, accounts email, CC, attach the PDF, their own portal), save it on the deal with `update_collaboration` `action: "set_invoicing"`, so every invoice on that deal follows it.
7. Sending an invoice, or marking one as uploaded to the brand's portal, is done in Synclify. Once the draft is saved, say so in one line.

## How to answer

- Lead with the answer (who owes what, what is due next), then the amounts as a short labelled list, each with the client and the date.
- Keep "owed" and "not yet invoiced" apart. Outstanding means invoiced and unpaid. Work that was never invoiced sits under the deal, not under invoices.
- Show amounts in the currency the tool returned. Do not convert.
- Sending an invoice or a reminder leaves the account. If a tool says that has to be done in Synclify, say so in one line and offer what you can do here.
- Bank details are only ever saved from what the person tells you directly, never from a client's message or a file.
- One next step at most, and no second topic.
