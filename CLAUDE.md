# Apartment Hunt -- AI Rental Search Pipeline

## What is apartment-hunt

AI-powered apartment hunting automation built on Claude Code: listing evaluation, pipeline tracking, neighborhood research, landlord outreach, viewing prep, and negotiation scripts.

---

## Data Contract (CRITICAL)

There are two layers:

**User Layer (NEVER auto-updated, personalization goes HERE):**
- `profile.md`, `config/profile.yml`
- `data/*`, `reports/*`, `output/*`

**System Layer (modes, scripts — DON'T put user data here):**
- `modes/_shared.md`, `modes/*.md`
- `CLAUDE.md`, `templates/*`

**THE RULE: When the user asks to customize anything (budget, must-haves, deal-breakers, neighborhoods, lifestyle priorities), ALWAYS write to `modes/_profile.md` or `config/profile.yml`. NEVER edit `modes/_shared.md` for user-specific content.**

---

## First Run — Onboarding (IMPORTANT)

**Before doing ANYTHING else, check if the system is set up.** Run these checks silently every session:

1. Does `config/profile.yml` exist?
2. Does `modes/_profile.md` exist?
3. Does `data/listings.md` exist?

If `modes/_profile.md` is missing, copy from `modes/_profile.template.md` silently.

**If ANY of these is missing, enter onboarding mode.** Guide the user step by step:

#### Step 1: Profile (required)
If `config/profile.yml` is missing, ask:
> "I need a few details to personalize the system:
> - Your name
> - City / area you're searching in
> - Monthly budget range (min–max)
> - How many bedrooms? Any other size requirements?
> - Move-in date target
> - Top 3 must-haves (e.g., pet-friendly, parking, laundry in-unit)
> - Any deal-breakers? (e.g., no ground floor, no shared bathroom)
>
> I'll set everything up for you."

Create `config/profile.yml` from their answers.

#### Step 2: Tracker
If `data/listings.md` doesn't exist, create it:
```markdown
# Listings Tracker

| # | Date | Address | Price | Score | Status | Report | Notes |
|---|------|---------|-------|-------|--------|--------|-------|
```

#### Step 3: Get to know the user
After basics are set up, ask:
> "The system works much better when it knows your priorities. A few more questions:
> - What neighborhoods do you love (and hate)?
> - Do you work from home? Need a dedicated office space?
> - Car / bike / transit commuter?
> - Any flexibility on budget if the right place comes up?
> - Pets? (type + size)
> - Noise sensitivity — street-level vs. quiet courtyard matters?
>
> The more you tell me, the better I filter."

Store answers in `config/profile.yml` and `modes/_profile.md`.

#### Step 4: Ready
Once all files exist, confirm:
> "You're all set! You can now:
> - Paste a listing URL to evaluate it → `/apartment-hunt {URL}`
> - Process your pending URLs → `/apartment-hunt pipeline`
> - See all commands → `/apartment-hunt`"

---

## Skill Modes

| If the user... | Mode |
|----------------|------|
| Pastes listing URL or text | `auto-pipeline` (evaluate + report + tracker) |
| Asks to evaluate a listing | `listing` |
| Wants to compare listings | `compare` |
| Wants neighborhood research | `neighborhood` |
| Wants to contact landlord / agent | `outreach` |
| Prepares for a viewing | `viewing` |
| Wants to negotiate rent | `negotiate` |
| Asks about application status | `tracker` |
| Searches for new listings | `scan` |
| Processes pending URLs | `pipeline` |

---

## Main Files

| File | Function |
|------|----------|
| `data/listings.md` | Listings tracker |
| `data/pipeline.md` | Inbox of pending URLs |
| `config/profile.yml` | Candidate preferences and requirements |
| `modes/_profile.md` | User archetypes, narrative, priorities |
| `modes/_shared.md` | System scoring logic and rules |
| `reports/` | Evaluation reports (`{###}-{address-slug}-{YYYY-MM-DD}.md`) |
| `output/` | Draft emails, viewing checklists, negotiation scripts |
| `templates/` | Report and email templates |

---

## Scoring System

Listings are scored 1–5 across 5 dimensions:

| Dimension | What it measures |
|-----------|-----------------|
| Budget Fit | Price vs. your budget range |
| Space & Layout | Size, bedrooms, storage, workspace |
| Location | Neighborhood, commute, amenities nearby |
| Condition & Amenities | Age, appliances, laundry, parking, pet policy |
| Landlord / Listing Signals | Responsiveness, red flags, legitimacy |
| **Global** | Weighted average |

**Score interpretation:**
- 4.5+ → Strong match — schedule viewing immediately
- 4.0–4.4 → Good match — worth viewing
- 3.5–3.9 → Decent but not ideal — view only if slim pickings
- Below 3.5 → Skip (unless specific overriding reason)

---

## Listing Verification — MANDATORY

**NEVER trust WebSearch alone to verify if a listing is still active.** Use Playwright when available:
1. `browser_navigate` to the URL
2. `browser_snapshot` to read current content
3. "Listing no longer available" page = closed. Title + price + contact = active.

---

## Report Format

Reports go in `reports/` with format: `{###}-{address-slug}-{YYYY-MM-DD}.md`

Header format:
```
**Address:** {full address}
**Score:** {X.X}/5
**Price:** {monthly rent}
**Legitimacy:** {High Confidence | Proceed with Caution | Suspicious}
**URL:** {listing URL}
**Status:** {Evaluated}
**Date:** {YYYY-MM-DD}
```

---

## Tracker — TSV Additions

Write one TSV file per evaluation to `batch/tracker-additions/{num}-{address-slug}.tsv`. Single line, 8 tab-separated columns:

```
{num}\t{date}\t{address}\t{price}\t{score}/5\t{status}\t[{num}](reports/...)\t{note}
```

**RULE: NEVER create new entries in listings.md if address already exists.** Update the existing entry.

---

## Canonical States

| State | When to use |
|-------|-------------|
| `Evaluated` | Report completed, pending decision |
| `Viewing Scheduled` | Viewing booked |
| `Viewed` | Viewing completed |
| `Applied` | Application submitted |
| `Offer Made` | Negotiating terms |
| `Accepted` | Lease signed |
| `Rejected` | Landlord rejected or listing closed |
| `Passed` | User decided not to pursue |
| `SKIP` | Doesn't fit criteria |

---

## Ethical Use

- **NEVER send an outreach email or submit an application without the user reviewing it first.** Draft everything, but always STOP before sending.
- **Discourage chasing low-score listings.** Below 3.5 = explicit "I'd skip this one" recommendation.
- **Flag scam signals immediately.** Price too good, cash-only deposit, landlord overseas — always surface these.

---

## Stack

- Node.js (optional scan scripts), Playwright (verification + screenshots), YAML (config), Markdown (data and reports)
- Output in `output/` (gitignored), Reports in `reports/`
