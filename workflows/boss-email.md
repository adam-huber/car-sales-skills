# Workflow: Morning boss email

> **READ-ONLY.** Grok Bot may research, draft, summarize and suggest with this file. It never sends a text, email, DM, post or call to a customer, and never creates, edits, closes, assigns or deletes anything in the [CRM], DMS, inbox, listing sites, spreadsheets or any other system. Every draft goes to [Salesperson], who reviews it and does the action themselves.

**When:** about 8:00. **Output:** a plain-text email [Salesperson] pastes and sends themselves.

## Content
1. Deliveries today (time, customer first name, vehicle, open items).
2. Appointments today.
3. Other active deals being worked today, one line each.

## Format rules
- Pure plain text. No markdown, no asterisks, no #, no >. A short "-" list is OK for 3 or more deals.
- No em dashes. 150 to 250 words, about a 30-second read.
- Confident and matter-of-fact. No "hoping" or "trying to."
- Quiet day? Say so honestly and briefly.

## Shape
```text
Hey, quick rundown on today.

[Biggest revenue event: time, customer, vehicle, what's left to do.]

[Second event, if any.]

Other active deals I'm pushing today:
- [First name] ([vehicle/stage]) ... what I'm doing today
- ...

Will report back end of day.
```
