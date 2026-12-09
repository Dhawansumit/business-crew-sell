---
name: biz-followup
description: >-
  The daily follow-up routine. Reads the sales board and shows who replied
  (answer them first), who is due a nudge and who to stop chasing. Drafts each
  nudge in a simple sequence (a quick reminder, then something of value, then
  a courteous final note), checks every draft, and logs it once you have sent
  it. Stops at the first reply, a booked call, a clear no, three follow-ups or
  30 days. Also revives quiet or lost deals after a sensible gap with one
  respectful message that brings something new. Good for prompts like "who is
  waiting on me", "no answer yet from", "send a reminder", "today's
  follow-ups", "nudge them", a morning routine, "winback", "old deals worth
  another try", "they went quiet", "reopen", "lost deals", "reconnect with old
  leads", "it's been a few months", or "check back in".
---

# biz-followup

**You get:** today's follow-up list in the right order, a checked draft for
each one, the board updated once you have sent them, and on request a short
list of quiet deals worth one more try, with one checked message each.

Toolkit: `python3 ../biz/bin/biz.py <command>` (the `biz` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

**Modes:** **daily** (default) runs steps 1 to 5. **Revive** ("winback", "they
went quiet", "old deals worth another try") runs steps 1, 6 and 7. Say which
mode is running.

## 1. Load the business and today's list

`python3 ../biz/bin/biz.py profile --json`: use `sender_name`,
`business_address`, `price`, `currency`, `language`, **Proof I can use** and
**What makes me different**. No profile? Run the `biz` skill's setup first.

```bash
python3 ../biz/bin/biz.py due
python3 ../biz/bin/biz.py board list --json
```

`due` groups deals into: they replied (your move), follow up now, coming up,
and stopped. Work through them in that order. Revive mode also reads the full
board.

## 2. They replied: answer first

A reply beats any nudge. Ask the user to paste what they said. Then:

- a question or interest: draft the answer, aim for a call
  (`python3 ../biz/bin/biz.py board move ID call --next-date ... --next-step "call"`)
- an objection: hand to `biz-objections`
- a clear no: thank them, stop, and move to lost with the reason

When a reply arrives on a contacted deal, move it so the chasing stops:
`python3 ../biz/bin/biz.py board move ID replied --next-date 2026-12-10 --next-step "answer their question"`

## 3. Follow up now: draft and check the nudge

Read the deal first (`board show ID`) to see which follow-up this is and what
was said before. Each nudge replies in the same thread, so the earlier message
sits below it.

| Follow-up | Purpose | Shape |
|---|---|---|
| 1 (day 3) | a quick reminder | two lines, the same easy ask |
| 2 (day 7) | something of value | one new idea, example or finding for them, no pressure |
| 3 (day 14) | a courteous final note | you will leave it there, and the door stays open |

Short, warm, specific to them. No guilt, no "just checking in" on its own, no
fake deadlines. For a deal at call, proposal or contract, the nudge is the next
step the deal names (for example, "send the revised price").

Check every draft: `python3 ../biz/bin/biz.py check email nudge.txt`. Use
`check cold` instead for nudges in a first-touch sequence to someone who has
never replied: they still need the address and opt-out. Fix every FIX line
before the user sees the draft.

## 4. The user sends, then log it

The user sends each one from their own account. After each send:

```bash
python3 ../biz/bin/biz.py board followed-up sharma --note "follow-up 2: sent the mobile booking checklist"
```

The board answers with the next date, or says the sequence is finished.

## 5. Stop rules

Stop chasing a deal when any of these happens: they reply, a call is booked,
a clear no, three follow-ups sent, or 30 days since the first message. `due`
lists these as stopped. A quiet deal is not a lost cause: revive mode can try
once more after a sensible gap. A clear no goes to lost:
`python3 ../biz/bin/biz.py board move ID lost --note "said no: happy with current agency"`

## 6. Revive quiet deals: pick the candidates

A deal qualifies only when all of these are true:

- it is **paused**, **lost for timing or budget**, or **stopped** in `due`
  (three follow-ups or 30 days with no reply)
- **a sensible gap**: 60 to 90 days since the last history entry, or the date
  they gave ("try me in April") has arrived
- no win-back has been sent before (look for "win-back" in its history)

Leave out every deal that said a clear no for any other reason, asked not to
be contacted, or chose someone else recently. Show the list with the reason
and the gap for each, and let the user pick.

**Something new, or nothing.** A win-back without news is just another nudge.
For each deal, find one real thing that has changed: **a result** (a number
from **Proof I can use**), **a change** (a new service, a new feature, a fix to
what worried them), **a smaller option** (a cheaper first step that fits the
budget they had), or **their news** (something public they announced since;
cite the page). If nothing has changed, say so, and suggest waiting.

## 7. Revive: one message, then stop

Under 120 words, in the same thread if there is one: remind them briefly,
without guilt, why you spoke and why it paused; the one new thing, in a
sentence or two; one easy question, and a clear line that you will not chase
if the answer is still no. Subject in plain words, for example "Mobile
bookings, a smaller way to start". No "just circling back", no fake deadline.
Run `python3 ../biz/bin/biz.py check email winback-mehta.txt` and fix every
FIX line before showing it. The user sends it from their own account.

**One message only.** Once sent, record it so no second win-back goes out:

```bash
python3 ../biz/bin/biz.py board note mehta --note "win-back sent: single-page fix at 9,000"
```

No reply means the deal stays where it is. If they re-engage, reopen the deal,
then move it to replied with a next step so it tops tomorrow's `due` list:

```bash
python3 ../biz/bin/biz.py board move mehta contacted --note "re-engaged after win-back"
python3 ../biz/bin/biz.py board move mehta replied --next-date 2026-12-11 --next-step "book a call"
```

Reopening a lost or paused deal at contacted restarts its follow-up clock, so
the old follow-ups do not count against it.

## 8. Hand over

```
FOLLOW-UPS TODAY
replied     bright-teeth: answer drafted, call proposed for Friday
sent        sharma-dental (2 of 3), smile-studio (proposal nudge)
stopped     old-clinic (3 follow-ups, no reply): revive after 60 days
calendar    python3 ../biz/bin/biz.py ics to refresh your calendar
next        biz-objections for the price question, biz-board forecast on Friday
```

Revive mode titles it WIN-BACK and uses `checked` (9 quiet or lost deals),
`picked` (3: 2 paused for budget, 1 stopped after 3 follow-ups), `skipped` (6:
clear no, too recent, or nothing new to say), `drafts` (3, each checked READY,
one message each) and `next` (daily mode if any of them reply).

Ask, by mode:

- daily: **"Are these sent? Shall I log them on the board?"**
- revive: **"Send these three, then I'll mark them so they're never chased twice?"**

Log what ran:
`python3 ../biz/bin/biz.py log add --skill biz-followup --kind followups --summary "3 follow-ups sent, 1 reply answered"`
`python3 ../biz/bin/biz.py log add --skill biz-followup --kind winback --summary "3 win-backs sent"`

## Never

- send anything; the user sends
- keep chasing after a reply, a booked call, a no, three follow-ups or 30 days
- use fake urgency, guilt or pretend a deadline exists
- log a follow-up the user has not confirmed sending
- invent a result, a client, a change or a reason to get in touch
- contact anyone who asked to stop or opted out, or revive a deal that said a
  clear no
- send a second win-back, or start a new follow-up sequence after one
