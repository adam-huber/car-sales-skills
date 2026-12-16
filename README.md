# Car Sales Assistant v1 (Read-Only Edition)

This is a starter kit for luxury auto salespeople who use Grok Bot, or another assistant, as a sales assistant. It comes from a real assistant that has worked a dealership sales desk every day. The rules, prompts, workflows and skills here are what held up in practice. Anything tied to one person, store or brand has been replaced with placeholders.

**Everything here is read-only.** Grok Bot researches, drafts, summarizes and suggests. You send every message and you make every change in your CRM. No file in this kit tells the bot to text, email or message a customer for you.

## Placeholders

| Placeholder | Replace with |
|---|---|
| [Salesperson] | Your first name, the way customers know you |
| [Dealership] | Your store's name |
| [City] | Your city |
| [Brand] / [Brands] | The new-car franchises you're allowed to sell |
| [CRM] | Your CRM or DMS (Tekion, VinSolutions, DealerSocket, eLead, etc.) |
| [Website] | Your store's public inventory site |
| [Inventory Sheet] | Whatever your store uses as the live new-car availability list |
| [Manager] | Your sales manager, or the person who approves pricing and trades |
| [Day Off] | Your regular day off, so the bot never offers it for an appointment |
| [Doc Fee] | Your store's documented doc fee, if you plan to mention it |

## Folder map

```
README.md            this file
START-HERE.md        guided setup. The assistant reads this after you drop the folder in.
OMITTED.md           what was left out of the export and why
rules/               hard rules. Paste these first.
prompts/             paste-ready instruction blocks and everyday asks
workflows/           daily jobs: inbox check, top 5, boss email, debrief, inventory, post-sale, prep
skills/              deeper how-to files Grok Bot loads for one kind of task
video/               outline for episode 1 of the YouTube series
```

## Drag and drop setup

Drop this folder into your bot or AI, or attach the files, and say: "Run Car Sales Assistant v1 setup."

The assistant should read `START-HERE.md` and walk you through it one question at a time. It asks who you are, which CRM you use, and where you check inventory. It then lists each skill and each workflow with a one-line explanation and asks which ones you want. Nothing is turned on until you say yes. It works with Tekion, VinSolutions, DealerSocket, eLead, or another CRM, and with whatever inventory list your store uses.

If the assistant does not start on its own, open `START-HERE.md` and paste it in.

## Manual setup (about 20 minutes)

Use this if you would rather paste the pieces yourself.

1. **Fill in the placeholders.** Copy the folder, then find and replace every [Placeholder] with your own details. Leave out anything you don't know yet rather than guessing.
2. **Paste the base instructions.** Open prompts/base-instructions.md and paste the block into your Grok Bot agent's instructions (its profile or description). That block is short on purpose and points at the rules.
3. **Add the rules.** Paste rules/00-read-only-charter.md and rules/01-store-and-pricing-rules.md into the same instructions. Add 02-voice-rules.md after you've built your voice profile (step 4). Paste the others as you start the workflows that need them.
4. **Build your voice profile.** Follow prompts/voice-profile-template.md. Give Grok Bot 20 to 30 of your real sent texts with customer names removed and have it fill in the template. Read the result and fix anything that doesn't sound like you.
5. **Add skills one at a time.** Each folder in skills/ is a single SKILL.md. Ask Grok Bot to save it as a skill ("save this as a skill called objection-playbook") or paste it into a chat when you need it. Start with objection-playbook, which is the easiest win.
6. **Turn on workflows last.** Each workflow file says when it runs, what it reads and what it hands you. Ask Grok Bot to set up a routine from that file only once you trust its drafts in chat.

## How to practice (do this before you trust it with a live customer)

- **Round 1, fake customers.** Make up three leads with no real names. Paste a fake text thread and ask: "Draft my reply to this. Follow my voice rules." Check the draft against the checklist in rules/02-voice-rules.md.
- **Round 2, objections.** Ask for replies to "I found it cheaper," "I need to talk to my wife," and "your trade number is low." Make sure no draft offers a discount, a trade number or a promise.
- **Round 3, a real thread, nothing sent.** Paste a real thread with the name changed. Compare the draft to what you actually sent. Tell the bot what it got wrong, in plain words. That feedback is what makes it sound like you.
- **Round 4, one workflow.** Run prompts/quick-prompts.md "Morning top 5" by hand for a week before you make it a routine.

## Things that trip people up (more in video/episode-01-outline.md)

- **Be specific.** "Make a cover sheet for [last name]" fails when two customers share that last name. Give a full name, stock or deal context.
- **The bot can't see your CRM unless a browser session is signed in.** If it hits a login page, it stops and tells you. It never types your password.
- **A draft is not a sent message.** Nothing went out until you sent it.
- **Systems disagree on inventory.** The CRM can show a sold car as in stock. Check the website and your live availability list before telling anyone a car is available.
- **Say "hold" in plain words.** If you tell the bot "hold off on that customer," it should keep a hold list and check it before every draft.

## License and credit

Free to use and adapt. The objection playbook draws on publicly taught sales methods (Jeremy Miner's NEPQ, Alex Hormozi, Matt Ryder, Brian Choi). Credit them if you teach from it.
