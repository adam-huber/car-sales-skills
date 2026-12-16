---
name: trim-package-answer
description: >-
  Use when a customer or salesperson asks about a [Brand] trim, package, option, standard equipment, spec, MSRP or EPA figure for a unit on the lot. Answers only from the knowledge base, cites every fact, and returns a draft.
read_only: true
---

> **READ-ONLY.** Grok Bot may research, draft, summarize and suggest with this file. It never sends a text, email, DM, post or call to a customer, and never creates, edits, closes, assigns or deletes anything in the [CRM], DMS, inbox, listing sites, spreadsheets or any other system. Every draft goes to [Salesperson], who reviews it and does the action themselves.

# Answer a trim, package or spec question

## Hard rules
- **Draft only.** Anything for a customer is a DRAFT for [Salesperson].
- **Cite every fact:** source name, model year and URL from the file's Sources list.
- **Never guess.** Missing or marked not verified means you say "not verified" and give the gap id.
- **Stay positive** about the customer, other brands and other dealers. Compare on facts.
- No VINs, no customer personal data, no incentives, financing or trade figures.

## Steps
1. Identify the vehicle: model year, model, trim, stock if given. Open the right model-year file.
2. Check the store's ownership rule for the unit. If [Salesperson] can't sell it, don't offer it, but you can still answer general product questions.
3. Find the fact in the file's sections (on our lot, official MSRP, trims, specs, standard equipment, packages, options, colors, model-year changes, EPA). Never answer from memory or from another model year unless the file labels it as a reference.
4. **MSRP:** quote only a figure the file shows, with its document and date, labeled "base MSRP, excludes destination and options, not our selling price." A dealer feed or website price is not MSRP.
5. **Packages on a specific unit:** listing pages often show loose equipment only. Say "the listing shows X, Y, Z. The exact factory package needs the window sticker" unless the file names the package.
6. Secondary sources only if the file uses them, and labeled "secondary."

## Output
Short answer, then evidence bullets ("fact (source, MY, URL)"), then not-verified caveats with gap ids. Customer-facing text is marked DRAFT for [Salesperson] to send.
