---
name: biz-forecast
description: >-
  Shows what is likely to close this month from the sales board: money already
  won, what is committed, the weighted likely figure and the best case.
  Explains how each stage is weighted, flags deals with no close date or stuck
  too long in one stage, and names the three deals to focus on this week. Good
  for prompts like "sales forecast", "how much closes this month", "how's the
  month looking", "pipeline value", "will I hit my target", "which deals
  matter", or "what should I focus on this week".
---

# biz-forecast

**You get:** this month's numbers in four lines, the deals that make them
unreliable, and the three deals most worth your time this week.

Toolkit: `python3 ../biz/bin/biz.py <command>` (the `biz` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the business and the forecast

`python3 ../biz/bin/biz.py profile --json`: use `currency`. No profile? Run
the `biz` skill's setup first.

```bash
python3 ../biz/bin/biz.py forecast
python3 ../biz/bin/biz.py forecast --month 2027-01
```

Default is this month. Add `--json` to read the deals behind the figures.

## 2. Read the four lines

| Line | Means | Use it for |
|---|---|---|
| already won | deals moved to won this month | the money that is real |
| commit | won plus contracts out for signature | the figure to plan spending on |
| likely | won plus each open deal times its stage chance | the honest middle |
| best case | won plus every open deal closing | the ceiling, rarely reached |

The stage chances are rough rules of thumb, not a prediction: lead 5%,
contacted 10%, replied 20%, call 35%, proposal 50%, contract 80%. A deal worth
40,000 at proposal adds 20,000 to likely. Say this plainly: the likely figure
is an estimate, and on a small board one deal swings it.

## 3. Flag what makes it unreliable

Read `python3 ../biz/bin/biz.py board list --json` and flag:

- **no close date**: the forecast counts these toward every month, which
  inflates it. Ask the user for a date, or move the deal on.
- **stuck**: the last move in the deal's history is long ago for its stage
  (as a guide: more than 14 days at replied or call, 21 at proposal, 10 at
  contract)
- **close date passed**: still open after the date it was meant to close
- **no value**: a deal worth 0 hides real money or is not a deal yet

Fix on the user's yes:

```bash
python3 ../biz/bin/biz.py board update smile --close-date 2026-12-31
python3 ../biz/bin/biz.py board move old-clinic paused --note "no reply since proposal; revisit in February"
```

Then re-run `forecast` and show both versions side by side.

## 4. Pick the three deals for this week

Rank open deals by value times stage chance, then prefer the ones where a
single action moves them a stage: a contract waiting for a signature, a
proposal waiting for a call, a reply waiting for an answer. For each, name the
one action and the skill that does it.

## 5. Hand over

```
FORECAST  2026-12
won         0
commit      50,000 (1 contract out)
likely      76,000 (estimate, weighted by stage)
best case   1,88,000
flags       2 deals with no close date, 1 stuck at proposal for 23 days
focus       contract-co: chase signature (biz-followup)
            smile-studio: book a call on the proposal (biz-followup)
            bright-teeth: answer the price question (biz-objections)
next        biz-board weekly tidy for the flags
```

Ask: **"Shall I set the missing close dates so the forecast is honest?"** Log it:
`python3 ../biz/bin/biz.py log add --skill biz-forecast --kind forecast --summary "Dec likely 76,000; focus: contract-co, smile-studio, bright-teeth"`

## Never

- present the likely figure as a promise or a fact
- change stages or dates to make the month look better
- count a deal as won before it is signed
- leave deals with no close date unflagged
