# What was left out of this export, and why

The source assistant ran at a real dealership for one salesperson. The items below were removed or rewritten on purpose.

## Removed for privacy
- **Every customer name, phone number, email, deal number, stock number and customer story.** That includes the hold and do-not-text lists (only an empty template is kept), example threads, cover sheet examples and lead lists. Customer data belongs in the CRM, not in a shared playbook.
- **The salesperson's personal details.** Name, personal phone, personal and business accounts, home servers, computer and printer names, family and household facts.
- **Credentials and secrets.** The original scheduled tasks had a notification-service login embedded in them. Removed. No password, token, API key, account id or internal hostname is in this kit.
- **Internal URLs and ids.** Spreadsheet ids, MCP server ids, storage paths and dealership site URLs.

## Removed to keep it brand-neutral
- **The dealership's name, city and group, plus manufacturer-specific programs.** Things like connected-services activation windows, owner-rewards apps, incentive deck names and confidential program tables became generic "[Brand] program" steps.
- **Store-specific stock-number prefix rules** (which prefixes one salesperson could sell). Replaced with "[your store's ownership rule]".
- **A specific doc fee amount and claims about other states' dealers.** Replaced with a placeholder you verify yourself.

## Removed because they write to systems or reach customers (read-only rule)
- **Auto-send rules.** The source allowed some messages (first contact, cadence follow-ups, appointment reminders, post-sale check-ins) to go out at 80% confidence or higher. All of that became "draft for the salesperson."
- **Sending texts from the salesperson's own phone or computer.** Removed completely.
- **CRM write steps.** Logging touches, posting notes, closing tasks, marking leads inactive, creating appointments, creating deals. Each one became "suggest it, the salesperson does it."
- **Marketplace posting and listing upkeep, and friend requests.** The listing workflow now stops at a draft listing.
- **Notification pushes.** The original jobs pushed alerts to a phone through a private service. That's environment-specific, so workflows now just deliver the result in the Grok Bot chat.
- **Deleting old files and pruning folders.** Removed. The bot suggests cleanup instead.
- **Writing to the wishlist, customer notes and knowledge base.** The bot now outputs the updated entry for you to paste. If you want the bot to keep your own notes files, you can relax that for files you own, but never for the CRM or anything customer-facing.

## Left out as too specific or not sales work
- **Click coordinates, browser profile names and screen positions** from the CRM and Marketplace guides. They break on any other screen. The navigation skill keeps the reusable parts: deep-linking, waiting for data, reading the thread bottom, and the never-click list.
- **The full CRM field-level guide** (several hundred lines). Only the read-only navigation workflow and its traps were kept.
- **Deal cover sheet PDF filler script and template.** It's tied to one store's paper form. workflows/cover-sheet-prep.md keeps the process, which is gathering fields and flagging blanks.
- **Social video, ad, SEO, consulting and personal skills** from the source config. Not part of the sales assistant job.
- **Deal logging to a commission spreadsheet.** Store-specific. The concept is noted in workflows/lead-hygiene.md.
- **Manufacturer-specific product knowledge files.** The two product skills were made brand-neutral instead.

## Rewritten because the original conflicted with the rules
- **Wishlist scoring once called a price 10% over budget "close enough to negotiate."** At a one-price store there's nothing to negotiate, so it now reads "close enough to show the value."
- **An old example offered a credit application link inside an objection reply.** Kept as a placeholder only. The salesperson decides when to send it.
