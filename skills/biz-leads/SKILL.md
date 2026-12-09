---
name: biz-leads
description: >-
  Builds a short list of prospects who fit the customer in the business
  profile, using public business sources only: business listings, company
  websites and public directories. For each one it notes the specific gap the
  user fixes, as seen on that business's own public site, and adds the good
  fits to the sales board. Quality over volume: 10 to 30 a batch. Good for
  prompts like "get me prospects", "businesses that fit my offer", "who should I contact", "build a
  prospect list", "lead list", "find clients", or "I need more customers".
---

# biz-leads

**You get:** a batch of 10 to 30 businesses that fit your customer, each with
the gap you spotted on their own site, and the good fits added to your sales
board as leads.

Toolkit: `python3 ../biz/bin/biz.py <command>` (the `biz` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the business

`python3 ../biz/bin/biz.py profile --json`: use `what_you_sell`, `customer`,
`problem_you_solve`, `country` and the **Off limits** section. No profile? Run
the `biz` skill's setup first.

Then check who is already on the board so nobody is added twice:

```bash
python3 ../biz/bin/biz.py board list
```

## 2. Sharpen the fit

Turn the profile's customer into a short filter the user agrees to before any
searching. Ask only what is missing:

- type of business and size (for example, independent clinics with 1 to 3 sites)
- where (city, region or country; default to the profile's country)
- the visible sign that they have the problem (a slow site, no online booking,
  a stale blog, job ads for the role you replace)
- anyone to skip (current clients, competitors, anything in **Off limits**)

The visible sign matters most. A lead without one is a guess.

## 3. Search public business sources

Use only information a business publishes about itself or that a public
directory lists about the business:

- business listings and maps entries (name, category, website, public phone)
- the company's own website (services, pricing pages, booking flow, blog dates)
- public industry directories, trade associations, chamber of commerce lists
- public job ads posted by the company

For each candidate, open their site and look for the visible sign. Write down
exactly what you saw and the page it was on. If you cannot see a gap, leave the
business off the list rather than invent one.

## 4. Score and trim

| Business | Website | Gap seen (page) | Fit 1-3 | Why |
|---|---|---|---|---|
| ... | ... | "booking form cuts off on mobile" (/book) | 3 | right size, clear gap |

- **3**: right type and size, a clear gap you fix
- **2**: right type, gap less certain
- **1**: weak fit; drop it

Keep 10 to 30. Ten strong leads beat a hundred weak ones: each will get a
researched, personal message later, which takes time.

## 5. Add the good fits

On the user's yes, add each fit-3 lead (and fit-2 if they want) to the board.
Put the source and the gap in the deal so the next skills can use them:

```bash
python3 ../biz/bin/biz.py board add --company "Sharma Dental" --stage lead \
  --source "sharmadental.example/book: booking form cuts off on mobile" \
  --note "fit 3: two sites, no online payments"
```

Leave `--name`, `--email` and `--role` empty for now. `biz-pitch` finds the
right role later, from public sources.

## 6. Hand over

```
LEADS ADDED
batch       18 checked, 12 added (9 fit 3, 3 fit 2), 6 dropped (no visible gap)
sources     business listings, company websites, regional dental association list
best three  sharma-dental, smile-studio, bright-teeth
next        biz-pitch: brief the best three, then write the first emails
```

Ask: **"Shall I research the top three before you reach out?"** Log it:
`python3 ../biz/bin/biz.py log add --skill biz-leads --kind leads --summary "12 leads added: ..."`

## Never

- collect personal or private data: home addresses, personal phones or emails,
  family details, private social accounts
- use bought, rented or scraped contact lists
- invent a gap you did not see on their own public pages
- add a business the profile lists as off limits, or one already on the board
- chase volume over fit
