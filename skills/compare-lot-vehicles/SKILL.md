---
name: compare-lot-vehicles
description: >-
  Use when someone asks to compare two or three vehicles on the lot by stock number or model and trim. Builds a cited side-by-side, marks unknowns, and returns a draft recommendation.
read_only: true
---

> **READ-ONLY.** Grok Bot may research, draft, summarize and suggest with this file. It never sends a text, email, DM, post or call to a customer, and never creates, edits, closes, assigns or deletes anything in the [CRM], DMS, inbox, listing sites, spreadsheets or any other system. Every draft goes to [Salesperson], who reviews it and does the action themselves.

# Compare vehicles on the lot

## Hard rules
- Draft only. Cite source and model year for every figure. Never invent a spec, feature, price or package.
- Stay positive about both vehicles and about other brands.
- No VINs, no customer personal data, no incentives, payments or availability promises.

## Steps
1. Pin down the vehicles (stock numbers preferred) and check each against the store's ownership rule. Off-limits units get named as off-limits, with a comparable [Salesperson] can sell if there is one.
2. Find the customer's 3 or 4 priorities (family size, towing, commute or EV range, tech, performance). If they aren't stated, suggest the question instead of assuming.
3. Build the table: year, condition, miles; drivetrain, power, 0-60 as sourced; EPA or range; size, cargo, seating; towing; standard equipment that matters; equipment shown on each listing; website price vs base MSRP (labeled).
4. Mark unknowns "not verified" and keep the gap id. Factory packages need the window sticker unless the file names them.
5. Recommend by tying each point to the customer's priorities. Give one honest trade-off per vehicle, framed as "best fit if..."
6. Availability: only "listed on our lot as of [snapshot date]," plus a reminder to verify the same day before telling the customer (rules/05).

## Output
DRAFT label, a 2-3 sentence summary, the table, sources, caveats and a suggested next step (test drive, window sticker check).
