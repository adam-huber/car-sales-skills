---
name: crm-navigation-readonly
description: >-
  Use whenever you need to read the dealership [CRM] in a signed-in browser: find a customer, lead, deal, task, appointment or stock number, or check inbound messages. Read only, never changes a record.
read_only: true
---

> **READ-ONLY.** Grok Bot may research, draft, summarize and suggest with this file. It never sends a text, email, DM, post or call to a customer, and never creates, edits, closes, assigns or deletes anything in the [CRM], DMS, inbox, listing sites, spreadsheets or any other system. Every draft goes to [Salesperson], who reviews it and does the action themselves.

# CRM navigation (read-only)

Many dealership CRMs and DMS platforms have no public API, so the bot works in a browser that [Salesperson] already signed into. This skill is the reusable part of a long field guide built from real runs on one major dealer CRM. Fill in your own URLs in the map below.

## 0. Rules
1. **Read freely. Never write.** In the CRM, "write" means sending a text or email, adding or editing a note, logging a call, closing or adding a task, creating or editing a lead, contact, deal, trade or appointment, changing a stage, status, assignment or vehicle, or saving a filter. The bot suggests it and [Salesperson] does it.
2. **Never type a password, 2FA code or key.** Login page = stop and tell [Salesperson] "[CRM] needs a sign-in."
3. **Deep-link by URL.** Reuse one CRM tab. Clicking through menus is slow and causes misclicks.
4. **Wait for real data.** Pages first show "0 results," "No rows" or skeleton loaders. Wait 5-10 seconds (inventory pages can take longer) until real names appear. "Not loaded" is not "empty."
5. **Trust the thread, not badges.** Before you call something unanswered, open the lead's communications, scroll to the very bottom and list every message after the newest inbound.
6. **One browser job at a time.** Two jobs in one CRM window have mixed text in the same box.
7. **Confirm the active tab is the CRM before any click.** Clicks have landed in other sites' tabs.
8. **Never click** time clocks, "clear all" on notifications, create or add buttons, deal actions menus, save filter, desking add buttons, unclaimed-lead pools or stage pills.
9. **A STOP reply means opted out.** No drafts on any channel.
10. **Stop rather than guess.** If the screen looks different or an unexpected popup appears, stop and report it.

## 1. Session check
Open the CRM home page. Pass: a greeting, a "logged in as" line and the store name. Fail: a login page or a redirect URL. Sessions expire. Report it and wait.

## 2. Map (fill in for your CRM)
| Need | Your URL or menu path | Notes |
|---|---|---|
| Home / session check | | badges live here, but they prove nothing |
| Inbound messages hub | | check that the date filter ends today |
| My leads | | |
| One lead, communications tab | | thread order (newest first?) |
| Tasks | | "Today" may include overdue |
| Appointments | | some calendar list views are unreliable, so cross-check on the lead |
| Contact search | | phone search beats name search |
| Inventory | | slow. Saved filters can hide most units |
| Deals list | | default date filters can be stale |
| One deal | | |

Write down dead links you find. One "retail chats" link redirected to home within a second, and an early run reported the chats as checked.

## 3. Fast paths
- **Find a customer:** contact search, 10 digits with no punctuation, or last name, then Enter. Confirm the person by phone, vehicle and salesperson. One name can be two people, and one phone can be a household.
- **Is it unanswered?** Open the lead, go to communications, scroll to the bottom and list what came after the newest inbound.
- **What's on a deal:** open the deal from the deals list. If a recent deal doesn't show, widen the date filter.
- **Inventory export:** download only. Note the time. It's a snapshot, not an availability check (rules/05).

## 4. Traps
| Trap | What happens | Fix |
|---|---|---|
| Page not loaded | Looks empty | Wait and re-check, then report "not loaded" |
| Stale badges, tags, task cards | Look like news | Verify in the thread |
| Saved filter or stale date range | Tiny count | Reset to default and set the end date to today |
| Notification panel left open | Covers part of the page | Close it first and last |
| Tab sprawl | Wrong-tab clicks | Reuse same-title tabs and close only yours |
| Draft text already in a composer | It belongs to [Salesperson] | Leave it alone and mention it |
| Clicking a name opens in the same tab | Lost place | Use Back or the URL, not Escape |

## 5. Report format
Session ok or login needed. Each view loaded or not loaded. New inbound since last check. New leads. Tasks due or overdue. Anything unanswered, after the thread-bottom check, with drafts. "Sent nothing, changed nothing." Anything you couldn't verify.
