---
name: biz-pitch
description: >-
  Researches a prospect, then writes the first email. A one-page brief from
  public sources (what they do, news, likely pains, who decides, three smart
  questions, the gap you noticed; facts sourced, guesses marked), then a short
  cold email with one observation, one idea, one easy ask, your real name,
  address and an easy opt-out, passed by the cold-email check. You send it.
  The brief also runs alone before a call. Good for prompts like "write the pitch", "cold email", "reach out to", "who
  should I email at", "first message", "contact this company", "pitch them",
  "look into this company", "prep me for the call", "what should I know
  about", "brief me on", "before my meeting with", or "look them up".
---

# biz-pitch

**You get:** a one-page brief you can read in two minutes, saved on the deal,
then the right role to write to and a first email that passes the cold-email
check, with the deal moved to contacted once you have sent it.

Toolkit: `python3 ../biz/bin/biz.py <command>` (the `biz` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

**Modes:** **pitch** (default) runs every step. **Brief only** ("brief me on X
before my call", "prep me for the call") runs steps 1 to 4 and hands over. If
the deal already carries a brief note, pitch mode reuses it and skips to step 5.

## 1. Load the business and the deal

`python3 ../biz/bin/biz.py profile --json`: use `what_you_sell`, `customer`,
`problem_you_solve`, `sender_name`, `business_address`, `country`, `language`
and **Proof I can use**. No profile? Run the `biz` skill's setup first. In
pitch mode, if `sender_name` or `business_address` is empty, stop and ask for
them: a cold email without them breaks anti-spam rules in most countries.

Find the deal and read what is already known (the source and gap from
`biz-leads`, earlier notes): `python3 ../biz/bin/biz.py board show sharma`.
Not on the board yet? Add it first:
`python3 ../biz/bin/biz.py board add --company "..." --source "..."`.

## 2. Gather public facts

Read, in this order, and keep the link for each fact: (1) their own website:
services, prices, locations, team page, blog or news; (2) their business
listing: category, size signals, public reviews; (3) recent public news or
press releases; (4) public job ads (a hiring post often names the exact pain);
(5) public work profiles of people in relevant roles (job title only). Stick
to the business and people's work roles; nothing about anyone's private life.

## 3. Write the brief

Keep it to one page. Mark every line as **fact** (with its source) or **guess**
(with the reason).

```markdown
# Brief: Sharma Dental (call on 2026-12-12)

**What they do:** family dental clinic, two sites (fact: sharmadental.example/about)
**Recent news:** opened a second site in October (fact: their news page)
**Likely pains:** front desk stretched across two sites (guess: two sites, one booking number)
**Who decides:** the owner-dentist signs; the practice manager runs bookings (fact: team page lists both roles)
**The gap I noticed:** booking form cuts off on mobile after the date field (fact: seen on sharmadental.example/book, 2026-12-09)
**Fit with what we sell:** we fix booking flows for clinics; proof we can mention: [only items from the profile's Proof section]

## Three questions to ask
1. How do most new patients book today, and how many give up halfway?
2. Since the second site opened, what has changed for the front desk?
3. If bookings from mobile went up next month, what would that be worth to you?
```

Good questions are open, about their numbers, and impossible to answer with a
yes or no. Avoid questions their own website already answers.

## 4. Save the brief to the deal

Save the full brief wherever the user keeps notes, and a short version on the
deal so the email, `biz-proposal` and `biz-objections` can use it:

```bash
python3 ../biz/bin/biz.py board note sharma --note "brief: 2 sites (news, Oct); mobile booking form breaks (/book); owner decides, practice manager runs bookings"
python3 ../biz/bin/biz.py board update sharma --role "Owner"
```

The second line records the decider's role, if the brief names one. Brief
only? Hand over now (step 8).

## 5. Find the right role to write to

Pick the person who owns the problem or the budget for it, not the most senior
name. In a small business that is often the owner; in a larger one, the head
of the team that feels the pain. Use public business sources only: the
company's team, about or contact page; their business listing; the person's
public work profile (job title and company only); the company's published
contact address for that role, or its general one. Record the role, and the
name and work email only if the business publishes them:

```bash
python3 ../biz/bin/biz.py board update sharma --name "Dr Sharma" --role "Owner" --email "info@sharmadental.example"
```

No published work address? Use the company's contact form or general inbox,
and say so. Never guess, buy or scrape an address. No gap found in the brief?
Stop: a pitch with nothing specific in it is spam.

## 6. Draft and check the email

Three parts, under 120 words: **one observation** only they could receive (the
exact gap, where you saw it); **one useful idea**, a small, concrete fix they
could use even without you; **one easy ask**, a yes or no question that costs
them a minute. Then your name, business name and address, and a plain opt-out.

```
Subject: The booking form at your new site

Hi Dr Sharma,

I saw you opened a second clinic in October. I tried to book a check-up on
your site from my phone this morning, and the form stopped after the date
field, so the booking never went through.

A shorter form with the date and time on one screen usually fixes this, and
you can keep your current booking system behind it.

Would it help if I sent a two-minute screen recording of what I saw?

Sumit Rao
Pixel Care, 12 MG Road, Pune
Not for you? Reply no and I won't follow up.
```

The subject says what the email is about. No "Re:" or "Fwd:" on a first
email, no fake familiarity, no false urgency. Save the draft, run
`python3 ../biz/bin/biz.py check cold draft.txt`, fix every FIX line and show
the result. Common fixes: a spam phrase (even "congratulations" trips it), a missing
address or opt-out, an unfilled placeholder, too many links. Only a READY
draft is shown to the user. Remind them once: anti-spam rules differ by
country, so check your country's rules (consent, footer, opt-out handling).

## 7. The user sends, then update the board

The user sends it from their own account. Once they confirm it went out:
`python3 ../biz/bin/biz.py board move sharma contacted --note "first email: booking form on mobile"`.
That starts the follow-up clock (day 3, 7 and 14) that `biz-followup` uses.

## 8. Hand over

```
PITCH READY
deal        sharma-dental
facts       6, each with a public source; 2 guesses, marked
decider     owner-dentist (practice manager runs bookings)
to          Owner, Sharma Dental (published general inbox)
hook        booking form stops after the date field on mobile
check       COLD EMAIL CHECK score 100 READY
after send  board move sharma contacted
next        biz-followup tomorrow morning
```

Brief only: title it BRIEF READY, keep the first three lines, and set `next`
to "take the 3 questions into the call, or biz-pitch for the first email".
Ask, by mode:

- pitch: **"Have you sent it? Shall I mark the deal as contacted?"**
- brief only: **"Want me to draft the first email from this, or is this for a call?"**

Log what ran: `python3 ../biz/bin/biz.py log add --skill biz-pitch --kind brief --deal sharma-dental --summary "brief before call"`
`python3 ../biz/bin/biz.py log add --skill biz-pitch --kind email --deal sharma-dental --summary "first email sent: ..."`

## Never

- send the email; the user sends it
- state a guess as a fact, or a fact without its source
- use personal or private data about anyone, or dig into their personal life,
  family, home or private accounts
- use purchased, rented or scraped lists, or guess personal email addresses
- invent news, numbers, clients or quotes, or mention results or clients that
  are not in the profile's proof
- copy the brief into an email as is; it is for the user's eyes
- write a deceptive subject line or pretend to be an existing contact
- show a draft that has not passed `check cold`, or drop the address or opt-out
