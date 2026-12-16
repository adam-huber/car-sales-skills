# Workflow: Inventory pull and wishlist match

> **READ-ONLY.** Grok Bot may research, draft, summarize and suggest with this file. It never sends a text, email, DM, post or call to a customer, and never creates, edits, closes, assigns or deletes anything in the [CRM], DMS, inbox, listing sites, spreadsheets or any other system. Every draft goes to [Salesperson], who reviews it and does the action themselves.

**When:** daily, or whenever inventory changes. **Reads:** a current inventory export or list, your wishlist (customers who told you what they want).

## Steps
1. Get the freshest inventory you can: the CRM inventory export (download only, no edits), [Website] or [Inventory Sheet]. Note how old it is.
2. Filter to what [Salesperson] can sell: new [Brands] plus pre-owned. Skip draft or unpriced units.
3. For each active wishlist entry, score every eligible unit 1 to 5:
   - **Make/model** is required. Known aliases count. A same-class substitute is a soft hit.
   - **Year:** within the range +/-1 is full credit, +/-2-3 partial, beyond 5 none.
   - **Price:** at or under budget full. Up to 110% partial (close enough to show the value). 110-125% minor. Blank price neutral.
   - **Miles:** at or under max full, up to 120% partial.
   - **Must-haves** (color, trim, third row): a match is a bonus, a clear contradiction is a deduction.
   - 5 = dead-on, 4 = one thing slightly off, 3 = worth a call, 2 = soft hit, 1 = loose.
4. **For each match scoring 3 or higher:** check availability the same day (rules/05). Then draft the "it just came in" text with the page link only if the page is live. Example shape: "Hey [Name], a [year color model] with [miles] miles just came in that fits what you were after. Here it is: [link]"
5. **Report** matches highest first, with the score, why, what still needs checking, and the draft. Output any wishlist updates (match notes, status) for [Salesperson] to save. Never delete wishlist history.
6. Report "no matches, X entries against Y units" when there's nothing, so you know it ran.
