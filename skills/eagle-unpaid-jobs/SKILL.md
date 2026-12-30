---
name: eagle-unpaid-jobs
description: Find completed Eagle Environmental jobs with no paid invoice on file, use QuickBooks to tell a missing invoice from a missing payment, and draft kind payment reminders by email or text. Use after a batch of invoices is filed, or when the user asks who hasn't paid, who owes us, unpaid or outstanding invoices, missing invoices, or chasing a customer for payment.
---

# Eagle Environmental: unpaid jobs

Run this after each round of `eagle-invoice-filing`. Compare the jobs we did with the paid
invoices on file, find out why each gap exists, then draft a kind reminder to the people
who really owe us.

**Invoices are not scanned until they are paid.** A scanned invoice means paid, even if
"payment due" is handwritten on it (the PAID stamp goes on later). A finished job with no
scanned invoice is **open**. Open is not the same as unpaid: the paper may be missing or
still waiting to be scanned, so never draft a reminder on the missing file alone.

## Step 1: List the completed jobs (Google Calendar, primary)

- Titles look like `<Tech> <code> <Town> <Street> HO <name> <phone> ... $<price> confirmed with check`.
  Billable codes are **J** (install) and **S** (service), including `D/S` and `D/J`.
  A plain **D** is an estimate: skip it.
- Skip anything that did not happen or is not billed: "Need to reschedule", "Move to later",
  "Hold", "no charge", "NC", warranty visits with no price, helper entries ("Vince help ...").
- The same address can appear twice because the job moved or had a return visit. Treat it as
  one job, dated by the last visit, unless each visit has its own price.
- Record: date, tech, town, street and number, name, phone, email, price, and the payment
  note (check, cash, card, "will mail a check", builder).
- **Cutoff:** invoices are scanned in batches. Find when the last batch was filed (newest
  modified date on the `I` files) and the latest job dates in it. Jobs after that are
  "not scanned yet", not missing. Say what the cutoff is.

## Step 2: Look for the paid invoice (Dropbox)

- Paid invoices are named `Street Number I Town.jpg` in the `{Town}` folder. Toll Brothers
  invoices are in `/_Toll Brothers payments`. Unfiled scans are in `/_Invoices`.
- Search **loosely first**: street name + town, without the number or street type. The
  calendar and the file often differ (`Fiske St` / `Fiske Street`, `Grove St` / `Grove Ave`).
  An exact search misses files that are there. Then check the number and that the file date
  fits this job, since an old invoice at the same address does not count.
- Also try town aliases from `eagle-invoice-filing`, and villages (Auburndale is Newton).
- A proposal still in `{Town} Proposals` supports "not filed yet".
- Toll Brothers pays later on account, so report open Toll jobs separately.

## Step 3: Check Gmail for the story (include Trash)

Search the street, the customer's email and the builder's name. Look for the invoice being
emailed, a reply about payment, a Zelle or deposit notice, a request for a W-9, insurance
certificate or setup packet, a complaint, or a reminder already sent.

## Step 4: Check QuickBooks

Eagle runs QuickBooks **Desktop** Enterprise, so use exported reports unless a working
connection has been set up. Ask for these, as Excel or CSV, covering the same dates:
1. **Transaction List by Customer**: shows invoices, payments and sales receipts. Needed
   because someone who paid on the spot may have no open invoice at all.
2. **Open Invoices** (or A/R Aging Detail): shows what is still owed and for how long.

Match on name, address and amount. Treat QuickBooks as read-only. Never change it.

## Step 5: Put each job in one group

| Group | What we found | Next step |
|---|---|---|
| **Paid, paper missing** | QuickBooks shows payment, no scan | Find and scan the invoice. Do not contact the customer. |
| **Never billed** | Nothing in QuickBooks, no invoice sent | Send the invoice first. Not a reminder. |
| **Waiting on us** | They asked for a W-9, certificate, setup form or a fix | Do our part, then follow up. |
| **Unpaid** | Invoice sent or left, no payment in QuickBooks | Draft a reminder. |
| **Can't tell** | QuickBooks not checked, or it doesn't match | List it for Kevin. No reminder. |

Show every job in every group with date, customer, town, amount, days since the job, and
why it is in that group. Give the total for **Unpaid** only. Add real unpaid jobs to
"Office items" on the Eagle To-Do List as payments to watch for.

## Step 6: Draft the reminder

**Always a draft. Kevin or the user approves each one before anything goes out.**
Check for a reminder in the last 14 days (email or text) and skip those people.

- Assume it was an oversight. Be warm, short and specific. No "overdue", "final notice",
  late fees or threats. Always leave room for "you may have already sent it".
- Homeowners: text if that is how they have been talking to us, otherwise email.
  Builders and managers: email, reply in the invoice thread, attach the invoice again.
- If there is an open problem with the job, sort that out first. Don't send a reminder.
- No answer after two reminders: suggest that Kevin call. Don't write a stronger letter.

Email, subject `Invoice for <Street>, <Town>`:

> Hi <First name>,
>
> Thank you again for having us out to <Street> on <date>. I hope the system is working
> well for you.
>
> I was going through our records and don't see that we've received payment yet for the
> <install / fan replacement>, which came to $<amount>. If it's already on the way, please
> disregard this and accept my thanks. If not, a check mailed to the address on the invoice
> would be great whenever you get a chance.
>
> If you need another copy of the invoice or have any questions, just reply here or call
> 508-393-7633.
>
> Thank you,
> Kevin
> Eagle Environmental

Text:

> Hi <First name>, it's Kevin from Eagle Environmental. Thanks again for having us out on
> <date>. I don't see the $<amount> payment in our records yet. If it's already on the way,
> please ignore this! If not, a check whenever you get a chance would be great. Any
> questions, call me at 508-393-7633. Thank you!

Texts can only be sent from Kevin's Mac. In the cloud, write the text out for him to send.
