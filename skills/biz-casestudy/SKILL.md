---
name: biz-casestudy
description: >-
  Turns a happy customer's real results into a short case study, with their
  permission. Gives interview prompts, writes a before and after from their
  own numbers and words, and keeps it marked DRAFT until the customer has
  approved the exact final text in writing. Any later edit needs approval
  again. Renders a clean HTML and PDF page. Good for prompts like  "write a
  case study", "turn this client into proof", "before and after story",
  "client success story", "ask them for a review we can use", "feature this
  customer", or when a won deal starts showing results.
---

# biz-casestudy

**You get:** interview prompts, a short before-and-after case study in the
customer's own words and numbers, and a clear record of their written approval
before anyone else sees it.

Toolkit: `python3 ../biz/bin/biz.py <command>` (the `biz` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the business and the deal

`python3 ../biz/bin/biz.py profile --json`: use `business_name`,
`what_you_sell`, `language` and **Off limits** (some clients cannot be named).
No profile? Run the `biz` skill's setup first.

```bash
python3 ../biz/bin/biz.py board show smile
```

The deal should be won, with results the customer can see. Too early? Note a
date to come back:
`python3 ../biz/bin/biz.py board note smile --note "case study: revisit in March once there are 3 months of numbers"`

## 2. Ask permission first

Before any interview, the user asks the customer whether they are happy to be
featured, and in what form: named, by role only, or anonymous. Record it:

```bash
python3 ../biz/bin/biz.py board note smile --note "case study: agreed to interview, named with logo, 2026-12-09"
```

## 3. Interview prompts

Give the user these to ask on a short call or by email:

1. What was going on before we started? What did it cost you?
2. What had you tried already?
3. What made you decide to go ahead?
4. What changed, and how do you measure it? Which numbers?
5. What would you say to a business like yours that is unsure?

Ask for numbers from their own records (bookings, hours, revenue, costs),
before and after, and the time period. Write their answers down word for word.

## 4. Write the draft

Under 300 words, marked DRAFT at the top:

```markdown
# DRAFT: How Smile Studio stopped losing mobile bookings

**Before:** [their words about the problem, with their number and period]
**What we did:** [two or three plain sentences]
**After:** [their numbers, the same measure, the same length of period]
**In their words:** "[an exact quote from the interview]"
Asha Menon, Owner, Smile Studio
```

Rules: their numbers and words only, exactly as given. Do not round up, add
adjectives to a quote, or merge two quotes. If a number is missing, leave it
out rather than estimate it. Results are theirs, over a stated period, not a
promise to the next customer.

## 5. Written approval of the exact text

The user sends the full final text to the customer and asks for a written yes
(an email reply is fine) to that exact version. Until then it stays DRAFT and
is not used anywhere.

When the approval arrives, record the date and what was approved:

```bash
python3 ../biz/bin/biz.py board note smile --note "case study APPROVED in writing 2026-12-15, version 2, by Asha Menon (email)"
```

Remove the DRAFT label only now, then render:

```bash
python3 ../biz/bin/biz.py doc casestudy-smile.md --kind case-study --out casestudy-smile
```

Any later edit, even one word, means the approval no longer covers it: mark it
DRAFT again and ask again.

## 6. Hand over

```
CASE STUDY
deal        smile-studio
status      APPROVED in writing 2026-12-15 (version 2)
numbers     mobile bookings finished: 61% -> 88% over 8 weeks (their records)
files       casestudy-smile.html, casestudy-smile.pdf
next        add the result to Proof I can use; Creator Crew skills, if installed, for posts
```

With approval, add the result to the profile's **Proof I can use** so other
skills can cite it. Ask: **"Has the customer approved this exact text in
writing?"** Log it:
`python3 ../biz/bin/biz.py log add --skill biz-casestudy --kind casestudy --deal smile-studio --summary "case study approved 2026-12-15"`

## Never

- publish, post or share it before the customer approves the exact text in writing
- reuse an approval for an edited version
- invent, round up or improve a number or a quote
- name a customer the profile lists as off limits, or who asked to stay anonymous
- post it anywhere; the user decides where it goes
