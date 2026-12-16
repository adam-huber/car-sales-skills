---
name: product-lookup
description: >-
  Use when answering a product question about a [Brand] vehicle from a product knowledge folder: what's on a stock unit, trim comparison, standard vs optional equipment, year-over-year changes.
read_only: true
---

> **READ-ONLY.** Grok Bot may research, draft, summarize and suggest with this file. It never sends a text, email, DM, post or call to a customer, and never creates, edits, closes, assigns or deletes anything in the [CRM], DMS, inbox, listing sites, spreadsheets or any other system. Every draft goes to [Salesperson], who reviews it and does the action themselves.

# Product lookup

Works on a product knowledge folder you keep: index.md, inventory-snapshot-<date>.md, GAPS.md, and one <year>-<model>.md per model year, each with a Sources list.

## Steps
1. Read index.md for which model years and trims are covered and the snapshot date. If the snapshot is more than a few days old, say so.
2. Pick the question type:
   - **"What's on this unit":** find it in the newest snapshot (year, model, trim, color, options), then open the model-year file for standard equipment and package contents. Flag whether [Salesperson] can sell it under the store's ownership rule.
   - **Trim comparison:** side by side, without prices: equipment, powertrain, key specs. Note what's on the lot and how many.
   - **Year over year:** read both files' "changes vs prior year" sections.
3. Check GAPS.md. If an open gap touches the answer, say "not verified" with the gap id.
4. Answer first, then the source and model year for each fact. Never add specs, prices, incentives or availability that aren't in the files or a cited official source.
5. If you needed a fact the files don't have, write up a proposed new gap (model, year, trim, field, which file) for [Salesperson] to add.
6. Anything customer-facing is a DRAFT, and it uses placeholders, never real customer details.
