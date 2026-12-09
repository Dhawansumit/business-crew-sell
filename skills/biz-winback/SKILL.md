---
name: biz-winback
description: >-
  Revives deals that went quiet or were lost for timing or budget reasons,
  after a sensible gap (60 to 90 days, or the date they asked for). Picks the
  right candidates from the sales board, drafts one respectful message that
  brings something new (a result, a change, a smaller option), checks it, and
  stops after that one message. Good for prompts like "winback", "old deals
  worth another try", "they went quiet", "reopen", "lost deals", "reconnect with old
  leads", "it's been a few months", or "check back in".
---

# biz-winback

**You get:** a short list of quiet or lost deals worth one more try, one
checked message for each, and the board updated if any of them come back.

Toolkit: `python3 ../biz/bin/biz.py <command>` (the `biz` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the business and the board

`python3 ../biz/bin/biz.py profile --json`: use `price`, `currency`,
`language`, **Proof I can use** and **What makes me different**. No profile?
Run the `biz` skill's setup first.

```bash
python3 ../biz/bin/biz.py board list --json
python3 ../biz/bin/biz.py due
```

## 2. Pick the candidates

A deal qualifies when all of these are true:

- it is **paused**, **lost for timing or budget**, or **stopped** in `due`
  (three follow-ups or 30 days with no reply)
- the gap is long enough: 60 to 90 days since the last history entry, or the
  date they gave ("try me in April") has arrived
- no win-back has been sent before (look for "win-back" in its history)

Leave out every deal that said a clear no for any other reason, asked not to
be contacted, or chose someone else recently. Show the list with the reason
and the gap for each, and let the user pick.

## 3. Find something new

A win-back without news is just another nudge. For each deal, find one real
thing that has changed:

- **a result**: a number from the profile's **Proof I can use**
- **a change**: a new service, a new feature, a fix to what worried them
- **a smaller option**: a cheaper first step that fits the budget they had
- **their news**: something public they announced since (cite the page)

If nothing has changed, say so, and suggest waiting rather than sending.

## 4. Draft the one message

Under 120 words, in the same thread if there is one:

1. remind them briefly, without guilt, why you spoke and why it paused
2. the one new thing, in a sentence or two
3. one easy question, and a clear line that you will not chase if the answer
   is still no

Subject in plain words, for example "Mobile bookings, a smaller way to start".
No "just circling back", no fake deadline.

```bash
python3 ../biz/bin/biz.py check email winback-mehta.txt
```

Fix every FIX line before showing it. The user sends it from their own account.

## 5. Log it, then stop

Once sent, record it so no second win-back goes out:

```bash
python3 ../biz/bin/biz.py board note mehta --note "win-back sent: single-page fix at 9,000"
```

One message only. No reply means the deal stays where it is.

If they re-engage, reopen the deal, then move it to replied with a next step
so it tops tomorrow's `due` list:

```bash
python3 ../biz/bin/biz.py board move mehta contacted --note "re-engaged after win-back"
python3 ../biz/bin/biz.py board move mehta replied --next-date 2026-12-11 --next-step "book a call"
```

Reopening a lost or paused deal at contacted restarts its follow-up clock,
so the old follow-ups do not count against it.

```
WIN-BACK
checked     9 quiet or lost deals
picked      3 (2 paused for budget, 1 stopped after 3 follow-ups)
skipped     6 (clear no, too recent, or nothing new to say)
drafts      3, each checked READY, one message each
next        biz-followup if any of them reply
```

Ask: **"Send these three, then I'll mark them so they're never chased twice?"**
Log it:
`python3 ../biz/bin/biz.py log add --skill biz-winback --kind winback --summary "3 win-backs sent"`

## Never

- contact anyone who said a clear no, asked to stop, or opted out
- send a second win-back, or start a new follow-up sequence after one
- invent a result, a change or a reason to get in touch
- send it; the user sends
