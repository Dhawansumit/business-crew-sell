---
name: biz-objections
description: >-
  Answers what a prospect actually said, honestly. Covers price, timing, "I
  need to ask my boss", "we already have someone", "send me some info" and
  trust, using only the real proof and terms in the business profile. Tells
  a concern from a real no, and when it is a no, stops and moves the deal to
  lost or paused with a note. Every answer is a draft for the user to send.
  Good for prompts like "what's a good answer to this", "they think it costs too
  much", "they want to wait", "they have to check with their manager",
  "handle this objection", "what do I say back", or pastes a prospect's reply
  they are unsure about.
---

# biz-objections

**You get:** a short, honest reply to what they said, or a clear call that it
is a no and the deal closed properly, with the objection logged on the deal.

Toolkit: `python3 ../biz/bin/biz.py <command>` (the `biz` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the business and the deal

`python3 ../biz/bin/biz.py profile --json`: use `price`, `currency`,
**Proof I can use**, **What makes me different** and **Off limits**. No
profile? Run the `biz` skill's setup first.

```bash
python3 ../biz/bin/biz.py board show bright
```

Ask the user to paste their exact words. Answer what they said, not what you
expect them to mean.

## 2. Concern or no?

A concern has a door in it: a question, a condition, a "not yet". A no closes
the door: "we are not interested", "please stop emailing", "we chose someone
else", or the same concern repeated after an honest answer.

If it is a no, do not argue. Draft a short thank-you that leaves things on
good terms, then go to step 5.

## 3. Find what sits under it

| They said | Often means | Honest move |
|---|---|---|
| "Too expensive" | not sure it pays back, or the budget is fixed | show what the problem costs them today in their numbers; offer a smaller scope, never a fake discount |
| "Not right now" | other priorities, or a real date | ask what changes and when; agree a date to come back |
| "I need to ask my boss" | they like it, someone else signs | offer a one-paragraph summary they can forward, or a short call with both |
| "We already have someone" | switching feels risky | ask what works and what does not; offer help with only the gap |
| "Send me some info" | a polite exit, or real interest | send one short page on their problem, and ask one question to see which |
| "How do I know you'll deliver?" | trust | real proof from the profile, clear terms, a small first step |

Ask one question back when you do not know which it is. A guess answered at
length wastes their time.

## 4. Draft the reply

Under 120 words. Acknowledge what they said in their words, answer it with
something real (a number from the deal notes, a proof item from the profile,
a term from the proposal), and end with one easy next step.

Use only proof the profile lists. No proof yet? Offer what is true instead: a
smaller first project, a short trial, a clear way to cancel.

```bash
python3 ../biz/bin/biz.py check email reply.txt
```

Fix every FIX line. The user sends it from their own account.

## 5. Log it on the deal

Every objection goes on the deal, so the pattern shows over time:

```bash
python3 ../biz/bin/biz.py board note bright --note "objection: price; offered single-site scope at 18,000"
python3 ../biz/bin/biz.py board update bright --next-date 2026-12-12 --next-step "hear back on smaller scope"
```

For a no or a not-now, close the deal properly:

```bash
python3 ../biz/bin/biz.py board move bright lost --note "no: chose another agency"
python3 ../biz/bin/biz.py board move bright paused --note "timing: budget opens in April" --next-date 2027-04-01
```

## 6. Hand over

```
OBJECTION
deal        bright-teeth
they said   "it's more than we budgeted"
reading     concern: budget fixed, value not doubted
reply       smaller single-site scope, checked READY
board       objection noted, next step 2026-12-12
next        biz-proposal for the smaller option if they say yes
```

Ask: **"Send this reply, or adjust it first?"** Log it:
`python3 ../biz/bin/biz.py log add --skill biz-objections --kind objection --deal bright-teeth --summary "price objection answered"`

## Never

- argue with a clear no, or keep selling after "please stop"
- invent proof, clients, results or a deadline to win the point
- cut the price without changing the scope, unless the user decides to
- send the reply; the user sends
- promise anything the profile lists as off limits
