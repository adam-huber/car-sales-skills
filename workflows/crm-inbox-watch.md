# Workflow: CRM inbox watch

> **READ-ONLY.** Grok Bot may research, draft, summarize and suggest with this file. It never sends a text, email, DM, post or call to a customer, and never creates, edits, closes, assigns or deletes anything in the [CRM], DMS, inbox, listing sites, spreadsheets or any other system. Every draft goes to [Salesperson], who reviews it and does the action themselves.

**Goal:** never leave a customer message unanswered, with a draft ready the moment you look.

**Needs:** a browser session you signed into [CRM]. Grok Bot can't see the CRM otherwise. A webhook or phone shortcut that pings the bot when a lead or message comes in works better than polling every few minutes.

## Steps
1. **Session check.** Open the CRM home page. If it's a login page, stop and report "[CRM] needs a sign-in." Never type credentials.
2. **Wait for real data.** CRM pages often show "0 results" or skeleton rows first. Wait until real names and non-zero counts show up. "Not loaded" is not "empty." Report which one it was.
3. **Read the inbound views:** the communications hub or retail chats list, new leads, today's tasks and appointments. Make sure date filters end today.
4. **For each candidate, open the thread and scroll to the very bottom.** List every message after the newest inbound. Badges, "unresponded" tags and task cards are often stale.
5. **Run rules/03-pre-draft-checklist.md.**
6. **Draft** the reply in [Salesperson]'s voice. Use skills/objection-playbook for objections.
7. **Report**, urgent first: deposits, pricing questions, appointment changes, new leads (aim for a response within 10 minutes), then everything else.

## Report format
```text
CRM session: ok / login needed      Inbound views: loaded / not loaded
URGENT
- WHO: [first name] | WHY NOW: asked to move tomorrow's appointment
  DRAFT for [Salesperson] to send: "..."
  CHECK: none
OTHER
- ...
NO REPLY NEEDED: [first name] ("Thanks!")
COULD NOT VERIFY: ...
SENT: nothing
```

## Traps from real use
- Two jobs sharing one browser tab once typed into the same text box and mixed up a message. Use one browser job at a time.
- A click meant for the CRM landed in another site's tab. Confirm the active tab before every click.
- A draft sitting in the CRM composer belongs to the salesperson. Don't touch it.
- One retail chats link quietly redirected to the home page, and an early run reported the chat list as checked. Confirm the page you're on really is the page you meant.
