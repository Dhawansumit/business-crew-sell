---
name: biz-board
description: >-
  Runs the sales board, the small CRM every Business Crew sales skill shares.
  Adds, moves, notes, updates, shows and lists deals, explains what each stage
  means, does a weekly tidy (stale deals, missing next steps, missing close
  dates) and exports follow-up dates to a calendar file. Good for prompts like
   "show my pipeline", "sales board", "CRM", "add a deal", "move this
  deal", "update the deal", "where are my deals", "tidy the pipeline", or
  "put follow-ups in my calendar".
---

# biz-board

**You get:** an up-to-date sales board, a clear next step on every open deal,
and your follow-up dates in your calendar.

Toolkit: `python3 ../biz/bin/biz.py <command>` (the `biz` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the business and the board

`python3 ../biz/bin/biz.py profile --json`: use `currency` and `customer`. No
profile? Run the `biz` skill's setup first.

```bash
python3 ../biz/bin/biz.py board list
```

The board lives in `~/.claude/business/board.json`, on the user's machine only.

## 2. The stages

| Stage | Means | Moves on when |
|---|---|---|
| lead | fits, not contacted yet | the first message is sent |
| contacted | first message sent, no answer | they reply |
| replied | they answered; your move | a call is booked |
| call | a call is booked or done | a proposal goes out |
| proposal | priced proposal sent | they accept the terms |
| contract | agreement sent for signature | it is signed (and paid, if upfront) |
| won | signed customer | |
| lost | a clear no | only by win-back, after a gap |
| paused | not now, for a stated reason | the date they gave |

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

## 4. The weekly tidy

Once a week, read `board list --json` and flag:

- **stale**: an open deal whose last history entry is more than 14 days old
- **no next step**: replied, call, proposal or contract with no `next_date`
- **no close date**: call, proposal or contract with no `close_date` (these
  count toward this month's forecast, which inflates it)
- **really lost**: a clear no still sitting in an open stage

Show the list, propose one fix per line, and apply each on the user's yes:

```bash
python3 ../biz/bin/biz.py board update smile --next-date 2026-12-15 --next-step "send revised price"
python3 ../biz/bin/biz.py board move old-clinic paused --note "budget frozen until April"
```

Use `paused` with a reason and a date for "not now"; use `lost` for a clear no.

## 5. Calendar

```bash
python3 ../biz/bin/biz.py ics
```

Writes `~/.claude/business/followups.ics` with every scheduled and due
follow-up. The user imports it into their calendar app; re-run after changes.

## 6. Hand over

```
BOARD TIDY
open deals  7, worth 3,12,000
fixed       2 next steps added, 1 close date set, 1 moved to paused
stale       smile-studio (no activity for 16 days)
calendar    5 follow-ups -> followups.ics
next        biz-followup for today's nudges, biz-forecast for the month
```

Ask: **"Apply these fixes to the board?"** Log it:
`python3 ../biz/bin/biz.py log add --skill biz-board --kind tidy --summary "weekly tidy: ..."`

## Never

- change a deal without the user's yes
- store more about a person than the deal needs (name, work role, work email)
- leave a clear no in an open stage, or delete history
- guess a deal value or close date; ask, or leave it empty and say so
