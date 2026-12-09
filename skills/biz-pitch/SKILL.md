---
name: biz-pitch
description: >-
  Writes the first email to a prospect. Finds the role that owns the budget or
  the problem, from public business sources only, then drafts a short,
  personal cold email: one specific thing you noticed, one useful idea, one
  easy ask, signed with your real name and business address and an easy way
  to say no. Every draft passes the cold-email check before you see it. You
  send it from your own account. Good for prompts like  "write the pitch",
  "cold email", "reach out to", "who should I email at", "first message",
  "contact this company", or "pitch them".
---

# biz-pitch

**You get:** the right role to write to, a short first email that passes the
cold-email check, and the deal moved to contacted once you have sent it.

Toolkit: `python3 ../biz/bin/biz.py <command>` (the `biz` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the business and the deal

`python3 ../biz/bin/biz.py profile --json`: use `what_you_sell`,
`sender_name`, `business_address`, `country`, `language` and **Proof I can
use**. No profile? Run the `biz` skill's setup first. If `sender_name` or
`business_address` is empty, stop and ask for them: a cold email without them
breaks anti-spam rules in most countries.

```bash
python3 ../biz/bin/biz.py board show sharma
```

Use the gap and the brief from the deal's notes. No gap noted yet? Run
`biz-research` first; a pitch with nothing specific in it is spam.

## 2. Find the right role

Pick the person who owns the problem or the budget for it, not the most senior
name. In a small business that is often the owner; in a larger one, the head
of the team that feels the pain. Use public business sources only:

- the company's team, about or contact page
- their business listing
- the person's public work profile (job title and company only)
- the company's published contact address for that role, or its general one

Record the role, and the name and work email only if the business publishes
them:

```bash
python3 ../biz/bin/biz.py board update sharma --name "Dr Sharma" --role "Owner" --email "info@sharmadental.example"
```

No published work address? Use the company's contact form or general inbox,
and say so. Never guess, buy or scrape an address.

## 3. Draft the email

Three parts, under 120 words:

1. **One observation** only they could receive: the exact gap, where you saw it.
2. **One useful idea**: a small, concrete fix they could use even without you.
3. **One easy ask**: a yes or no question that costs them a minute.

Then your name, business name and address, and a plain opt-out line.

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
email, no fake familiarity, no false urgency.

## 4. Check it

Save the draft and run the check. Fix every FIX line and show the result:

```bash
python3 ../biz/bin/biz.py check cold draft.txt
```

Common fixes: a spam phrase (even "congratulations" trips it), a missing
address or opt-out, an unfilled placeholder, too many links. Only a READY
draft is shown to the user. Remind them once: anti-spam rules differ by
country, so check your country's rules (consent, footer, opt-out handling).

## 5. The user sends, then update the board

The user sends it from their own account. Once they confirm it went out:

```bash
python3 ../biz/bin/biz.py board move sharma contacted --note "first email: booking form on mobile"
```

That starts the follow-up clock (day 3, 7 and 14) that `biz-followup` uses.

```
PITCH READY
to          Owner, Sharma Dental (published general inbox)
hook        booking form stops after the date field on mobile
check       COLD EMAIL CHECK score 100 READY
after send  board move sharma contacted
next        biz-followup tomorrow morning
```

Ask: **"Have you sent it? Shall I mark the deal as contacted?"** Log it:
`python3 ../biz/bin/biz.py log add --skill biz-pitch --kind email --deal sharma-dental --summary "first email sent: ..."`

## Never

- send the email; the user sends it
- use purchased, rented or scraped lists, or guess personal email addresses
- use personal or private data about anyone
- write a deceptive subject line or pretend to be an existing contact
- show a draft that has not passed `check cold`, or drop the address or opt-out
- mention results or clients that are not in the profile's proof
