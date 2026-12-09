---
name: biz-board
description: >-
  Runs the sales board, the small CRM every Business Crew sales skill shares.
  Adds, moves, notes, updates, shows and lists deals, explains what each stage
  means, does a weekly tidy (stale or stuck deals, missing next steps, missing
  close dates), exports follow-up dates to a calendar file, and gives the
  monthly forecast: money already won, committed, the weighted likely figure,
  the best case, and the three deals to focus on this week. Good for prompts
  like "show my pipeline", "sales board", "CRM", "add a deal", "move this
  deal", "update the deal", "where are my deals", "tidy the pipeline", "put
  follow-ups in my calendar", "sales forecast", "how much closes this month",
  "how's the month looking", "pipeline value", "will I hit my target", "which
  deals matter", or "what should I focus on this week".
---

# biz-board

**You get:** an up-to-date sales board, a clear next step on every open deal,
your follow-up dates in your calendar, and on request this month's numbers in
four lines with the three deals most worth your time this week.

Toolkit: `python3 ../biz/bin/biz.py <command>` (the `biz` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

**Modes:** **board** (default) covers day-to-day changes, the weekly tidy and
the calendar (steps 1 to 5). **Forecast** ("how's the month looking", "what
should I focus on") runs steps 1, 4, 6 and 7. Say which mode is running.

## 1. Load the business and the board

`python3 ../biz/bin/biz.py profile --json`: use `currency` and `customer`. No
profile? Run the `biz` skill's setup first.

```bash
python3 ../biz/bin/biz.py board list
```

The board lives in `~/.claude/business/board.json`, on the user's machine only.

## 2. The stages

| Stage | Means | Moves on when | Chance |
|---|---|---|---|
| lead | fits, not contacted yet | the first message is sent | 5% |
| contacted | first message sent, no answer | they reply | 10% |
| replied | they answered; your move | a call is booked | 20% |
| call | a call is booked or done | a proposal goes out | 35% |
| proposal | priced proposal sent | they accept the terms | 50% |
| contract | agreement sent for signature | it is signed (and paid, if upfront) | 80% |
| won | signed customer | | |
| lost | a clear no | only by a revive in `biz-followup`, after a gap | |
| paused | not now, for a stated reason | the date they gave | |

The chance column is what the forecast weights each open deal by: rough rules
of thumb, not a prediction.

## 3. Day-to-day commands

```bash
python3 ../biz/bin/biz.py board add --company "Smile Studio" --name "Asha" --value 48000 --source "clinic directory"
python3 ../biz/bin/biz.py board move smile call --next-date 2026-12-12 --next-step "discovery call"
python3 ../biz/bin/biz.py board note smile --note "wants it live before the January rush"
python3 ../biz/bin/biz.py board update smile --value 60000 --close-date 2026-12-31
python3 ../biz/bin/biz.py board show smile
```

A deal can be named by its id or any unique part of the company or name.
`--value` is in the profile's currency. `add` takes `--stage` to start later
than lead. Every change is stamped in the deal's history.

To see one stage: `python3 ../biz/bin/biz.py board list --stage proposal`.

## 4. The weekly tidy (and what makes the forecast unreliable)

Once a week, and before every forecast, read
`python3 ../biz/bin/biz.py board list --json` and flag:

- **stale**: an open deal whose last history entry is more than 14 days old
- **stuck**: the last move is long ago for its stage (as a guide: more than 14
  days at replied or call, 21 at proposal, 10 at contract)
- **no next step**: replied, call, proposal or contract with no `next_date`
- **no close date**: call, proposal or contract with no `close_date`; the
  forecast counts these toward every month, which inflates it. Ask the user
  for a date, or move the deal on.
- **close date passed**: still open after the date it was meant to close
- **no value**: a deal worth 0 hides real money or is not a deal yet
- **really lost**: a clear no still sitting in an open stage

Show the list, propose one fix per line, and apply each on the user's yes:

```bash
python3 ../biz/bin/biz.py board update smile --next-date 2026-12-15 --next-step "send revised price"
python3 ../biz/bin/biz.py board update smile --close-date 2026-12-31
python3 ../biz/bin/biz.py board move old-clinic paused --note "budget frozen until April"
```

Use `paused` with a reason and a date for "not now"; use `lost` for a clear no.

## 5. Calendar

```bash
python3 ../biz/bin/biz.py ics
```

Writes `~/.claude/business/followups.ics` with every scheduled and due
follow-up. The user imports it into their calendar app; re-run after changes.

## 6. The monthly forecast

```bash
python3 ../biz/bin/biz.py forecast
python3 ../biz/bin/biz.py forecast --month 2027-01
```

Default is this month. Add `--json` to read the deals behind the figures.

| Line | Means | Use it for |
|---|---|---|
| already won | deals moved to won this month | the money that is real |
| commit | won plus contracts out for signature | the figure to plan spending on |
| likely | won plus each open deal times its stage chance | the honest middle |
| best case | won plus every open deal closing | the ceiling, rarely reached |

A deal worth 40,000 at proposal adds 20,000 to likely. Say this plainly: the
likely figure is an estimate, and on a small board one deal swings it. If
step 4 fixed anything, re-run `forecast` and show both versions side by side.

## 7. Pick the three deals for this week

Rank open deals by value times stage chance, then prefer the ones where a
single action moves them a stage: a contract waiting for a signature, a
proposal waiting for a call, a reply waiting for an answer. For each, name the
one action and the skill that does it.

## 8. Hand over

```
BOARD TIDY
open deals  7, worth 3,12,000
fixed       2 next steps added, 1 close date set, 1 moved to paused
stale       smile-studio (no activity for 16 days)
calendar    5 follow-ups -> followups.ics
next        biz-followup for today's nudges, or the forecast for the month
```

Forecast mode uses this block instead:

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
next        the weekly tidy for the flags
```

Ask, by mode:

- board: **"Apply these fixes to the board?"**
- forecast: **"Shall I set the missing close dates so the forecast is honest?"**

Log what ran:
`python3 ../biz/bin/biz.py log add --skill biz-board --kind tidy --summary "weekly tidy: ..."`
`python3 ../biz/bin/biz.py log add --skill biz-board --kind forecast --summary "Dec likely 76,000; focus: contract-co, smile-studio, bright-teeth"`

## Never

- change a deal without the user's yes
- change stages or dates to make the month look better
- store more about a person than the deal needs (name, work role, work email)
- leave a clear no in an open stage, or delete history
- guess a deal value or close date; ask, or leave it empty and say so
- leave deals with no close date unflagged
- present the likely figure as a promise or a fact
- count a deal as won before it is signed
