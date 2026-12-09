---
name: biz-contract
description: >-
  Drafts a plain-English services agreement from what was actually agreed:
  the parties, the services, the fee and payment schedule, the term, who owns
  the work, confidentiality, a cap on liability, cancellation and signature
  lines. Rendered as HTML and PDF stamped "not legal advice", with a strong
  recommendation to have a qualified lawyer review it. The user sends it. Good
  for prompts like "draft an agreement", "service agreement", "they accepted
  the proposal", "terms of engagement", "agreement for the client", "statement of
  work", or once a proposal is accepted.
---

# biz-contract

**You get:** a clear first draft of a services agreement that matches what you
and the client agreed, marked as a draft and not legal advice, ready for a
lawyer to review and for you to send.

Toolkit: `python3 ../biz/bin/biz.py <command>` (the `biz` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the business and the deal

`python3 ../biz/bin/biz.py profile --json`: use `business_name`,
`sender_name`, `business_address`, `country`, `currency` and **Off limits**.
No profile? Run the `biz` skill's setup first.

```bash
python3 ../biz/bin/biz.py board show smile
```

Read the accepted proposal (the option they chose, price, timeline, terms).
The contract repeats what was agreed; it does not add new commercial terms.

## 2. Confirm the facts

Ask only for what is missing, in one message:

- the client's legal business name and address, and who signs for them
- the start date and the term (a one-off project, or monthly until cancelled)
- the payment schedule and when invoices are due
- anything special agreed on the call (extra deliverables, exclusions)

Never fill a gap with a guess. Leave a clearly marked blank instead.

## 3. Draft the agreement

Plain English, short sentences, numbered sections:

1. **Parties**: both legal names and addresses
2. **Services**: what is included, and what is not
3. **Fee and payment**: amounts in the profile's currency, schedule, due
   dates, tax treatment, late payment
4. **Term**: start date, end date or rolling term
5. **Changes**: how extra work is agreed and priced (in writing first)
6. **Ownership of work**: who owns the deliverables and when (usually on full
   payment); what the provider keeps (its own tools, templates, know-how)
7. **Confidentiality**: both sides keep the other's private information private
8. **Liability**: a cap (often the fees paid in the last few months), and no
   liability for indirect losses
9. **Cancellation**: notice period, what is paid for work already done
10. **General**: the governing law left for the user and lawyer to set for
    their country; entire agreement
11. **Signatures**: name, title, date, for both parties

Begin the document with: "DRAFT for discussion. Not legal advice. Have a
qualified lawyer in your country review this before anyone signs."

## 4. Render it

```bash
python3 ../biz/bin/biz.py doc contract-smile.md --kind contract --out contract-smile
```

`--kind contract` stamps every page's footer with "Draft for discussion. Not
legal advice: have a qualified lawyer review before signing." Show the paths
it prints.

## 5. Lawyer, then the user sends

Recommend plainly that a qualified lawyer reviews it before it is sent,
especially liability, ownership and governing law, which vary by country. The
user sends it from their own account and handles signatures in their own tool.
No payment link or invoice is created here.

Once the user confirms it has gone out:

```bash
python3 ../biz/bin/biz.py board move smile contract --next-date 2026-12-14 --next-step "check signature" --close-date 2026-12-20
```

When it is signed, `python3 ../biz/bin/biz.py board move smile won`.

```
CONTRACT DRAFT
deal        smile-studio, option B
sections    11, 2 blanks marked for the user (client signatory, governing law)
files       contract-smile.html, contract-smile.pdf (stamped not legal advice)
review      a qualified lawyer, before sending
next        biz-casestudy once they have results
```

Ask: **"Will you have a lawyer look at this before you send it?"** Log it:
`python3 ../biz/bin/biz.py log add --skill biz-contract --kind contract --deal smile-studio --summary "contract draft prepared"`

## Never

- call the draft legal advice, or say it is ready to sign without review
- add terms the two sides did not agree
- choose a governing law or jurisdiction for the user
- send it, collect signatures or create a payment for the user
