---
name: product-gap-fill
description: >-
  Use when answers come back from a sales manager or another source for open product knowledge questions, to propose exactly where each answer goes and which gaps close.
read_only: true
---

> **READ-ONLY.** Grok Bot may research, draft, summarize and suggest with this file. It never sends a text, email, DM, post or call to a customer, and never creates, edits, closes, assigns or deletes anything in the [CRM], DMS, inbox, listing sites, spreadsheets or any other system. Every draft goes to [Salesperson], who reviews it and does the action themselves.

# Product gap fill (proposal only)

## Steps
1. Match each answer to its gap id. If it has no id, match by model, year, trim and field, and say how confident the match is.
2. Look up the gap in GAPS.md for the file and section it belongs in.
3. Write the proposed text, word for word or as a faithful plain summary, with the source as "<who answered>, <date>." Remove "not verified" only for what the answer actually covers.
4. Propose the GAPS.md change: closed (date, source), still open with a note, or a new gap if the answer raised one.
5. If the folder's files are generated from templates by a script, say which template to edit.
6. Report what would close, what stays open, and any conflict with an earlier sourced fact. Flag conflicts and never overwrite them silently.
7. [Salesperson] or whoever owns the knowledge base applies the edits.
