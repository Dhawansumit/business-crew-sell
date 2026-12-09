---
name: biz-followup
description: >-
  The daily follow-up routine. Reads the sales board and shows who replied
  (answer them first), who is due a nudge and who to stop chasing. Drafts each
  nudge in a simple sequence (a quick reminder, then something of value, then
  a courteous final note), checks every draft, and logs it once you have sent it.
  Stops at the first reply, a booked call, a clear no, three follow-ups or 30
  days. Good for prompts like "who is waiting on me", "no answer yet from",
  "send a reminder", "today's follow-ups", "nudge them", or a morning routine.
---

# biz-followup

**You get:** today's follow-up list in the right order, a checked draft for
each one, and the board updated once you have sent them.

Toolkit: `python3 ../biz/bin/biz.py <command>` (the `biz` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the business and today's list

`python3 ../biz/bin/biz.py profile --json`: use `sender_name`,
`business_address`, `language` and **Proof I can use**. No profile? Run the
`biz` skill's setup first.

```bash
python3 ../biz/bin/biz.py due
```

`due` groups deals into: they replied (your move), follow up now, coming up,
and stopped. Work through them in that order.

## 2. They replied: answer first

A reply beats any nudge. Ask the user to paste what they said. Then:

- a question or interest: draft the answer, aim for a call
  (`python3 ../biz/bin/biz.py board move ID call --next-date ... --next-step "call"`)
- an objection: hand to `biz-objections`
- a clear no: thank them, stop, and move to lost with the reason

When a reply arrives on a contacted deal, move it so the chasing stops:
`python3 ../biz/bin/biz.py board move ID replied --next-date 2026-12-10 --next-step "answer their question"`

## 3. Follow up now: draft the nudge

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

## 4. Check every draft

```bash
python3 ../biz/bin/biz.py check email nudge.txt
```

Use `check cold` instead for nudges in a first-touch sequence to someone who
has never replied: they still need the address and opt-out. Fix every FIX line
before the user sees the draft.

## 5. The user sends, then log it

The user sends each one from their own account. After each send:

```bash
python3 ../biz/bin/biz.py board followed-up sharma --note "follow-up 2: sent the mobile booking checklist"
```

The board answers with the next date, or says the sequence is finished.

## 6. Stop rules

Stop chasing a deal when any of these happens: they reply, a call is booked,
a clear no, three follow-ups sent, or 30 days since the first message. `due`
lists these as stopped. A quiet deal is not a lost cause: `biz-winback` can
try once more after a sensible gap. A clear no goes to lost:
`python3 ../biz/bin/biz.py board move ID lost --note "said no: happy with current agency"`

## 7. Hand over

```
FOLLOW-UPS TODAY
replied     bright-teeth: answer drafted, call proposed for Friday
sent        sharma-dental (2 of 3), smile-studio (proposal nudge)
stopped     old-clinic (3 follow-ups, no reply): win-back after 60 days
calendar    python3 ../biz/bin/biz.py ics to refresh your calendar
next        biz-objections for the price question, biz-forecast on Friday
```

Ask: **"Are these sent? Shall I log them on the board?"** Log it:
`python3 ../biz/bin/biz.py log add --skill biz-followup --kind followups --summary "3 follow-ups sent, 1 reply answered"`

## Never

- send anything; the user sends
- keep chasing after a reply, a booked call, a no, three follow-ups or 30 days
- use fake urgency, guilt or pretend a deadline exists
- log a follow-up the user has not confirmed sending
- invent a result or client to make a nudge stronger
