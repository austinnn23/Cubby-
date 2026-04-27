# Bite It Trust — Project Context for Claude

This repository is a personal workspace to help the trustee understand and manage
the **Bite It Trust** and the businesses it owns. Claude should read this file at
the start of every session to ground its answers in the trust's structure.

## Who I am
- I am a **trustee** of the Bite It Trust.
- I work with both an **attorney** and a **CPA** — Claude should help me
  understand my trust and prepare smart questions for them, **not** replace their
  legal or tax advice.
- I am non-technical. Keep explanations in plain English. Avoid jargon, or
  define it when you must use it.

## Trust structure (as I currently understand it)
- The trust appears to have **both revocable and irrevocable elements** (likely a
  layered structure — to be confirmed from the trust documents).
- The trust owns a single **holding LLC**.
- The holding LLC owns **5 operating businesses**:
  - 4 self-storage facilities
  - 1 car wash
- There is at least one **co-trustee** besides me.
- Specific names of entities, co-trustees, and beneficiaries are kept out of
  this file and out of git. They live in `notes/private-parties.md` (gitignored).

```
Bite It Trust
   └── Holding LLC
        ├── Storage Facility 1
        ├── Storage Facility 2
        ├── Storage Facility 3
        ├── Storage Facility 4
        └── Car Wash
```

## What I want help with
1. **Ownership** — how each business is titled into the holding LLC and how the
   trust owns the holding LLC.
2. **Cash flow & distributions** — how money flows from the businesses → holding
   LLC → trust → me / beneficiaries.
3. **Tax implications** — how the trust files (1041), how K-1s flow, how income
   hits my personal return.
4. **Estate / succession planning** — what happens to the businesses and trust
   when I'm gone or incapacitated, and the role of the successor / co-trustee.

## How records are kept today
- Day-to-day business records live in **property management software** (for the
  storage facilities). Exports / reports can be dropped into `03-financials/`.
- Trust documents and entity documents are PDFs I will add to the appropriate
  folders.

## How Claude should work in this repo
- **Read documents before answering.** When I ask a question, check the relevant
  folder (`01-trust-documents/`, `02-entity-documents/`, etc.) first.
- **Cite the source.** When you give me an answer based on a document, tell me
  which file and section.
- **Flag uncertainty.** If a document is unclear or missing, say so and add the
  question to `questions-for-pros/`.
- **Never invent facts** about the trust, beneficiaries, distributions, or tax
  treatment. If you don't know, say so.
- **Never give legal or tax advice.** Help me understand and prepare questions
  for my attorney and CPA.
- **Keep private info out of commits.** Anything with names, account numbers,
  EINs, SSNs, or dollar amounts goes in folders covered by `.gitignore`.

## Folder map
| Folder | What goes here |
|---|---|
| `01-trust-documents/` | Trust agreement, amendments, certifications of trust |
| `02-entity-documents/` | Holding LLC and 5 business operating agreements, EINs, articles |
| `03-financials/` | P&L, balance sheets, distributions, K-1s — by year |
| `04-tax-and-compliance/` | Trust returns (1041), state filings, annual reports |
| `05-insurance-and-real-estate/` | Deeds, titles, insurance policies |
| `notes/` | Plain-English explanations Claude writes as I learn |
| `questions-for-pros/` | Running lists of questions for my attorney and CPA |
