---
name: biz-proposal
description: >-
  Turns call notes into a priced proposal the same day. Their problem in their
  own words and numbers, two or three options with clear prices taken from the
  profile or the saved pricing plan, a timeline, the terms and one next step.
  Checked before it goes out and rendered as a clean HTML and PDF page. Good
  for prompts like  "write the proposal", "send them a quote", "price this
  up", "they asked for a proposal", "after the call", "make an offer", or
  "options and pricing".
---

# biz-proposal

**You get:** a one-to-two page proposal in the buyer's own numbers, with two or
three priced options, checked and rendered as HTML and PDF, ready for you to
send today.

Toolkit: `python3 ../biz/bin/biz.py <command>` (the `biz` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the business, the price and the deal

`python3 ../biz/bin/biz.py profile --json`: use `price`, `currency`,
`business_name`, **Proof I can use** and **Off limits**. No profile? Run the
`biz` skill's setup first. If `~/.claude/business/plan/pricing.md` or
`plan/offer.md` exists, read them: prices come from there, not from a guess.

```bash
python3 ../biz/bin/biz.py board show smile
```

## 2. Get the call notes

Ask the user to paste or dictate their notes. Pull out, in the buyer's words:

- the problem, and what it costs them (time, money, lost customers)
- what they want to be true afterwards, and by when
- who else decides, and anything that worried them

If the cost is not in the notes, ask for it or leave it out. Never invent their
numbers. An estimate the buyer gave counts; mark it "your estimate".

## 3. Shape two or three options

- **A smaller option** that fixes the core problem
- **The recommended option**, the one that fits what they said they want
- **Optionally, a bigger one** for more scope or speed

Each has what they get, the price, and the timeline. Prices come from the
profile or the pricing plan; if this deal needs a different price, the user
decides it. No price set at all? Run `biz-pricing` first.

## 4. Write it

```markdown
# Proposal: online bookings for Smile Studio

Prepared for Asha Menon, Smile Studio, on 2026-12-09.

## Where you are today
In your words: "about a third of people who start a booking on a phone never finish it."
Your estimate: 40 lost bookings a month, at roughly 1,500 each, about 60,000 a month.

## Options
| Option | What you get | Price | Timeline |
|---|---|---|---|
| A. Fix | a one-screen mobile booking form | 18,000 one-time | 2 weeks |
| B. Fix and care (recommended) | A, plus monthly speed and booking checks | 18,000 + 4,000 per month | starts within 7 days |

## Terms
- 50% to start, 50% on go-live; monthly care billed at the start of each month
- cancel the monthly care any time with 30 days' notice; prices exclude tax

## Next step
Pick an option by replying and we will book the kick-off for the week of 2026-12-14.
```

Use the profile's currency throughout and state whether tax is included.

## 5. Check and render

```bash
python3 ../biz/bin/biz.py check offer proposal-smile.md
python3 ../biz/bin/biz.py doc proposal-smile.md --kind proposal --out proposal-smile
```

`check offer` needs the problem in numbers, what they get, the price, when,
and the refund or cancel terms, and rejects fake urgency. Fix every
FIX line. `doc` writes HTML and, if Chrome is installed, a PDF, with a
"valid for 30 days" footer.

## 6. The user sends, then update the board

The user sends it from their own account. No payment link or invoice is made
here; the user creates those in their own tools once the buyer says yes.

```bash
python3 ../biz/bin/biz.py board move smile proposal --next-date 2026-12-12 --next-step "check they got the proposal" --close-date 2026-12-31
python3 ../biz/bin/biz.py board update smile --value 66000
```

Set `--value` to the recommended option's first-year or project value.

```
PROPOSAL READY
deal        smile-studio
options     A 18,000 / B 18,000 + 4,000 a month (recommended)
check       OFFER CHECK score 100 READY
files       proposal-smile.html, proposal-smile.pdf
next        biz-followup in 3 days; biz-contract once they choose
```

Ask: **"Send it today? Shall I move the deal to proposal?"** Log it:
`python3 ../biz/bin/biz.py log add --skill biz-proposal --kind proposal --deal smile-studio --summary "proposal sent: option B recommended"`

## Never

- invent the buyer's numbers, quotes or a result you have not delivered
- set a price the user has not agreed, or create a payment link or invoice
- add a fake deadline or "only two slots left"
- send it; the user sends
