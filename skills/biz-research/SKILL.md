---
name: biz-research
description: >-
  Writes a one-page brief on a prospect before a call or a pitch: what the
  business does, recent public news, the pains they are likely to have, who
  decides, three smart questions to ask and the gap you noticed. Every fact
  cites the public page it came from; guesses are marked as guesses. Saves the
  brief as a note on the deal. Good for prompts like "look into this company",
  "prep me for the call", "what should I know about", "brief me on",
  "before my meeting with", or "look them up".
---

# biz-research

**You get:** a one-page brief you can read in two minutes before a call or a
pitch, with every fact sourced, and a short version saved on the deal.

Toolkit: `python3 ../biz/bin/biz.py <command>` (the `biz` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the business and the deal

`python3 ../biz/bin/biz.py profile --json`: use `what_you_sell`, `customer`,
`problem_you_solve`, `language` and the **Proof I can use** section. No
profile? Run the `biz` skill's setup first.

Find the deal and read what is already known (the source and gap from
`biz-leads`, earlier notes):

```bash
python3 ../biz/bin/biz.py board show sharma
```

Not on the board yet? Add it first:
`python3 ../biz/bin/biz.py board add --company "..." --source "..."`.

## 2. Gather public facts

Read, in this order, and keep the link for each fact:

1. their own website: services, prices, locations, team page, blog or news
2. their business listing: category, size signals, public reviews
3. recent public news or press releases about the business
4. public job ads (a hiring post often names the exact pain)
5. public work profiles of the people in relevant roles (job title only)

Stick to the business and people's work roles. Nothing about anyone's private
life.

## 3. Write the brief

Keep it to one page. Mark every line as **fact** (with its source) or **guess**
(with the reason).

```markdown
# Brief: Sharma Dental (call on 2026-12-12)

**What they do:** family dental clinic, two sites (fact: sharmadental.example/about)
**Recent news:** opened a second site in October (fact: their news page)
**Likely pains:** front desk stretched across two sites (guess: two sites, one booking number)
**Who decides:** the owner-dentist signs; the practice manager runs bookings
  (fact: team page lists both roles)
**The gap I noticed:** booking form cuts off on mobile after the date field
  (fact: seen on sharmadental.example/book, 2026-12-09)
**Fit with what we sell:** we fix booking flows for clinics; proof we can mention:
  [only items from the profile's Proof section]

## Three questions to ask
1. How do most new patients book today, and how many give up halfway?
2. Since the second site opened, what has changed for the front desk?
3. If bookings from mobile went up next month, what would that be worth to you?
```

Good questions are open, about their numbers, and impossible to answer with a
yes or no. Avoid questions their own website already answers.

## 4. Save it to the deal

Save the full brief wherever the user keeps notes, and a short version on the
deal so `biz-pitch`, `biz-proposal` and `biz-objections` can use it:

```bash
python3 ../biz/bin/biz.py board note sharma --note "brief: 2 sites (news, Oct); mobile booking form breaks (/book); owner decides, practice manager runs bookings"
```

If the brief names the person who decides, record the role:
`python3 ../biz/bin/biz.py board update sharma --role "Owner"`.

## 5. Hand over

```
BRIEF READY
deal        sharma-dental
facts       6, each with a public source
guesses     2, marked
decider     owner-dentist (practice manager runs bookings)
next        biz-pitch to write the first email, or take the 3 questions into the call
```

Ask: **"Want me to draft the first email from this, or is this for a call?"**
Log it:
`python3 ../biz/bin/biz.py log add --skill biz-research --kind brief --deal sharma-dental --summary "brief before call"`

## Never

- state a guess as a fact, or a fact without its source
- dig into anyone's personal life, family, home or private accounts
- invent news, numbers, clients or quotes
- copy the brief into an email as is; it is for the user's eyes
