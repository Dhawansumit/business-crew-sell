<img src="assets/report.svg" width="100%" alt="Business Crew Sell: find them, follow up, and close, without the chaos">

<p>
<img src="https://img.shields.io/badge/free-MIT-15803d?style=flat-square" alt="MIT">
<img src="https://img.shields.io/badge/any-currency-6f675c?style=flat-square" alt="Any currency">
<img src="https://img.shields.io/badge/API%20keys-none-6f675c?style=flat-square" alt="No API keys">
<img src="https://github.com/Dhawansumit/business-crew-sell/actions/workflows/tests.yml/badge.svg" alt="tests">
</p>

## The short version

Eight Claude skills that find and close customers. They build a list of prospects from public sources, research each one, write short personal emails that pass an anti-spam check, keep every deal on a sales board, draft follow-ups that stop at the right time, answer objections honestly, and turn a call into a priced proposal and a contract draft the same day.

## How a sales week goes

<img src="assets/journey.svg" width="100%" alt="Monday find prospects and email them, every day follow up, as needed answer pushback, after a call send a proposal, on a yes a contract">

| When | You ask Claude | Skill | You walk away with |
|---|---|---|---|
| Monday | *"Find me 20 clinics that fit"* | `/biz-leads` | prospects with the gap you can fix, on the board |
| Monday | *"Brief me and write the first email"* | `/biz-pitch` | a one-page brief and a checked draft |
| Every day | *"Who do I follow up with today?"* | `/biz-followup` | replies to answer, nudges drafted, who to stop |
| As needed | *"They said it's too expensive"* | `/biz-objections` | an honest answer, or a clear stop |
| After a call | *"Turn my notes into a proposal"* | `/biz-proposal` | a priced proposal as a PDF |
| On a yes | *"Draft the contract"* | `/biz-contract` | a plain-English draft, not legal advice |
| Month end | *"What will close this month?"* | `/biz-board` | commit, likely and best case |

## Numbers, not hype

The sales board is one file on your computer. A real day on it:

```
$ biz.py due

  THEY REPLIED, YOUR MOVE
    lotus-spa                         they replied; answer them

  FOLLOW UP NOW
    city-vets              2026-12-13 follow-up 1 of 3
```

```
$ biz.py forecast

  commit       ₹12,00,000   (won + contracts out)
  likely       ₹10,12,500   (each open deal weighted by its stage)
  best case    ₹13,95,000   (every open deal closes)
```

Follow-ups go out on day 3, 7 and 14 after first contact and stop at the first reply, a booked call, a clear no,
three nudges or 30 days. `biz.py ics` puts them in your calendar.

## What's inside

| Skill | What it does |
|---|---|
| `/biz-leads` | Prospects that fit your customer, from public business sources, with the gap you can fix. |
| `/biz-pitch` | A one-page brief on the company and who decides, then a short personal cold email that passes the anti-spam check. |
| `/biz-board` | Your sales board: every deal, stage and next step in one file, plus what will close this month. |
| `/biz-followup` | Who replied, who is due, who to stop, and one respectful message to revive quiet deals later. |
| `/biz-objections` | Honest answers to price, timing and trust objections, and knowing when to stop. |
| `/biz-proposal` | A priced proposal from your call notes, the same day, as a PDF. |
| `/biz-contract` | A plain-English services agreement draft, stamped not legal advice. |
| `/biz-casestudy` | A before-and-after from a happy customer, used only after they approve the exact text. |

## Install

**In the Claude desktop app**

1. Copy this page's address: `https://github.com/Dhawansumit/business-crew-sell`
2. In Claude, open **Plugins**, then **Add**, then **Add marketplace**
3. Paste the address and click **Sync**
4. Click **Install** next to *Business crew sell*.

Typing `/plugin` into a normal chat does not work: use the Plugins screen, or Claude Code below.

**In Claude Code** (the terminal, or the Code tab in the desktop app)

```
/plugin marketplace add Dhawansumit/business-crew-sell
/plugin install business-crew-sell@business-crew-sell
```

Then type `/biz` once and answer a few questions about what you sell. Every Business Crew skill reads that profile.

## The rules it follows

1. Drafts only. You send every email, proposal and contract from your own account.
2. No payments created for you. It writes prices and terms; you invoice.
3. Honest numbers. No invented customers, results or market figures; estimates show their working.
4. Simulations are labelled. A simulated buyer panel is a rehearsal, never proof.
5. Cold email follows anti-spam basics: public business information, your real name and address, an easy opt-out.
6. Raising money stays private and one to one. Contracts and term sheets are drafts, not legal advice.

## Questions

**Does it send the emails?** No. It drafts; you send from your own account.

**Is cold email legal?** Rules differ by country. The crew uses public business information only, adds your name, address and an opt-out, and tells you to check your local rules.

**Can I import my deals?** Add them with `biz.py board add`; the board is a plain JSON file you own.

## Part of Business Crew

| Pack | For |
|---|---|
| [Hub](https://github.com/Dhawansumit/business-crew) | your profile, the guided path, the weekly review |
| [Validate](https://github.com/Dhawansumit/business-crew-validate) | test the idea before you spend |
| **Sell** | find, follow up, close |
| [Fund](https://github.com/Dhawansumit/business-crew-fund) | raise when the numbers say so |

All four share one profile, one sales board and one toolkit (`skills/biz/bin/biz.py`, plain Python, nothing to install).

---

MIT licence, see [LICENSE](LICENSE) · Drafts and analysis, not legal, tax or financial advice.
