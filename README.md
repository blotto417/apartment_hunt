# 🏠 apartment-hunt

AI-powered property search pipeline built on Claude Code — evaluate rentals or purchases, compare listings, track viewings, prep negotiations, and never miss a good unit.

---

## Quick Start

1. Open this folder in Claude Code
2. Paste any listing URL — Claude evaluates it automatically
3. Or run `/apartment-hunt` to see all commands

---

## Commands

| Command | What it does |
|---------|-------------|
| `/apartment-hunt {URL}` | **Auto-pipeline** — evaluate + save report + update tracker |
| `/apartment-hunt listing` | Full A–E evaluation of a single listing |
| `/apartment-hunt compare` | Side-by-side comparison of 2–5 listings |
| `/apartment-hunt neighborhood` | Deep research on a neighborhood (vibe, safety, commute, market) |
| `/apartment-hunt outreach` | Draft a message to the owner or agent |
| `/apartment-hunt viewing` | Generate a tailored pre-viewing checklist |
| `/apartment-hunt negotiate` | Build a negotiation strategy with ready-to-use scripts |
| `/apartment-hunt tracker` | Dashboard of all tracked listings and their current status |
| `/apartment-hunt scan` | Search platforms for new listings matching your profile |
| `/apartment-hunt pipeline` | Batch-evaluate all pending URLs from `data/pipeline.md` |

**Tip:** Drop multiple URLs into `data/pipeline.md`, then run `/apartment-hunt pipeline` to evaluate them all at once and get a ranked summary. For surfing, use `/apartment-hunt scan`

---

## How Scoring Works

Every listing is scored across 5 dimensions:

| Dimension | Weight | What it measures |
|-----------|:------:|-----------------|
| Budget Fit | 30% | Price vs. your budget (monthly rent or total purchase price) |
| Space & Layout | 20% | Size, bedrooms, balcony, storage, natural light |
| Location | 20% | Neighborhood match, commute, radius filter, walkability |
| Condition & Amenities | 20% | AC, furnishing, legal status (buy), building systems |
| Source & Listing Signals | 10% | Owner vs. agency, legitimacy, scam signals |

**Score guide:**

| Score | Meaning |
|-------|---------|
| **4.5 – 5.0** | 🔥 Strong match — schedule a viewing immediately |
| **4.0 – 4.4** | ✅ Worth viewing |
| **3.5 – 3.9** | ⚠️ Decent but not ideal — only if alternatives are slim |
| **Below 3.5** | ❌ Skip |

> ⚠️ If Source & Signals tier is **Suspicious**, the global score is capped at 2.5 regardless of other dimensions.

---

## Sample Report — Batch of 6 Listings

> This is an example of what `/apartment-hunt pipeline` produces after processing a batch.
> Your real reports are saved individually in `reports/` and the tracker in `data/listings.md`.

---

### 📊 Quick Comparison

| # | Address | Price/tháng | Score | Balcony | AC | Budget | Source | Verdict |
|---|---------|-------------|:-----:|:-------:|:--:|:------:|:------:|---------|
| [001](#001--nguyễn-khuyến-p12) | Nguyễn Khuyến, P12 | 4,500,000 | **3.6** | ❓ | ✅ | ✅ | Direct broker | ⚠️ Ask first |
| [002](#002--phạm-văn-đồng-p11) | Phạm Văn Đồng, P11 | 5,500,000 | 2.9 | ✅ | ❓ | ❌ +22% | Agency | ❌ Skip |
| [003](#003--nguyễn-văn-thương-p25) | Nguyễn Văn Thương, P25 | 5,000,000 | 3.1 | ❌ | ✅ | ❌ +11% | Direct broker | ❌ Skip |
| [004](#004--bùi-hữu-nghĩa-p1) | Bùi Hữu Nghĩa, P1 | 6,500,000 | 3.2 | ✅ | ✅ | ❌ +44% | Direct broker | ❌ Over budget |
| [005](#005--phan-văn-trị-p11) | Phan Văn Trị, P11 | 6,500,000–6,700,000 | 2.0 | ✅ | ❓ | ❌ +44% | Agency | ❌ Skip |
| [006](#006--bùi-hữu-nghĩa-p2) | Bùi Hữu Nghĩa, P2 | 5,000,000 | 2.4 | ❌ | ❌ | ❌ +11% | Unknown | ❌ Skip |

---

### 📈 Score Breakdown

| # | Budget (30%) | Space (20%) | Location (20%) | Condition (20%) | Source (10%) | **Global** |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| 001 | 4.0 | 2.5 | 4.0 | 3.5 | 4.5 | **3.6** |
| 002 | 2.0 | 4.0 | 3.5 | 3.0 | 3.0 | **2.9** |
| 003 | 3.0 | 2.5 | 3.5 | 3.5 | 4.0 | **3.1** |
| 004 | 1.0 | 4.0 | 4.0 | 4.5 | 4.5 | **3.2** |
| 005 | 1.0 | 3.5 | 3.0 | 2.5 | 2.5 | **2.0** |
| 006 | 3.0 | 1.5 | 3.5 | 2.0 | 2.5 | **2.4** |

---

### 🔑 Must-Have Checklist

| # | Balcony | AC | ≤ 4.5M VND | Bình Thạnh | Legitimacy |
|---|:-------:|:--:|:----------:|:----------:|:----------:|
| 001 | ❓ Unconfirmed | ✅ | ✅ | ✅ | High Confidence |
| 002 | ✅ | ❓ Unconfirmed | ❌ | ✅ | Proceed with Caution |
| 003 | ❌ | ✅ | ❌ | ✅ | High Confidence |
| 004 | ✅ | ✅ | ❌ | ✅ | High Confidence |
| 005 | ✅ | ❓ Unconfirmed | ❌ | ✅ | Proceed with Caution |
| 006 | ❌ | ❌ | ❌ | ✅ | Proceed with Caution |

---

### Listing Cards

#### 001 · Nguyễn Khuyến, P12
**Score 3.6/5 · 4,500,000 VND/tháng · Source: Direct broker (6+ years on platform)**

| | |
|---|---|
| Type | Duplex mới xây — loft layout |
| Size | 30 m² |
| Balcony | ❓ Not mentioned — **must confirm before viewing** |
| AC | ✅ Confirmed |
| Furnished | ✅ Fully (bed, fridge, wardrobe, kitchen) |
| Parking | ✅ Street-front |
| Elevator | ❓ Likely walk-up |

**Why it ranks #1:** Only listing within budget. New build, AC confirmed, central P12 location, trusted contact.  
**Why not higher:** Balcony is the must-have and it's unconfirmed. If absent → hard miss.  
**Action:** Call broker (0906 379 188) — ask: *"Có ban công hoặc sân thượng không?"*

---

#### 002 · Phạm Văn Đồng, P11
**Score 2.9/5 · 5,500,000 VND/tháng (+22%) · Source: Agency (partial address)**

| | |
|---|---|
| Size | 40 m² — largest in batch |
| Balcony | ✅ Private balcony confirmed |
| AC | ❓ Not mentioned — deal-breaker risk |
| Noise | ⚠️ Major arterial road — heavy traffic |
| Furnished | ✅ Modern design, fingerprint lock |

**Why it scores low:** 22% over budget AND AC unconfirmed — two simultaneous hard problems.  
**Reconsider if:** Budget can flex to 5.5M AND AC is confirmed.

---

#### 003 · Nguyễn Văn Thương, P25
**Score 3.1/5 · 5,000,000 VND/tháng (+11%) · Source: Direct broker**

| | |
|---|---|
| Size | 25–28 m² |
| Balcony | ❌ None |
| AC | ✅ Confirmed |
| Elevator | ✅ |
| Security | ✅ 24/7 guard |
| Nearby | Near Pearl Plaza, Landmark 81 |

**Why it scores low:** No balcony is a hard must-have miss. Also 11% over budget.

---

#### 004 · Bùi Hữu Nghĩa, P1
**Score 3.2/5 · 6,500,000 VND/tháng (+44%) · Source: Direct broker · 💡 Bookmark**

| | |
|---|---|
| Size | 25 m² |
| Balcony | ✅ Confirmed |
| AC | ✅ Confirmed |
| Parking | ✅ Underground garage |
| Elevator | ✅ |
| Security | ✅ 24/7 |
| Location | Near Q1 border — best location in batch |

**Best amenity set in the entire batch.** Would score 4.5+ if on budget. Bookmark for if budget increases to 5.5–6M VND.

---

#### 005 · Phan Văn Trị, P11
**Score 2.0/5 · 6,500,000–6,700,000 VND/tháng (+44%) · Source: Agency (no street number)**

Student-oriented complex. 44% over budget. AC unconfirmed. Variable pricing. Partial address only. Skip.

---

#### 006 · Bùi Hữu Nghĩa, P2
**Score 2.4/5 · 5,000,000 VND/tháng (+11%) · Source: Unknown**

Sparse "phòng dịch vụ" listing. No AC (deal-breaker). No balcony (must-have miss). Furnishing unknown. Skip.

---

### 🎯 Bottom Line

> **#001 is the only viable candidate.** One question decides it.
> Call the broker and ask about the balcony — if yes, schedule immediately.
> If no, expand the search: the 3–4.5M VND + balcony combination is rare in Bình Thạnh. Most balcony units sit at 5M+.

---

## File Structure

```
apartment-hunt/
├── README.md                        ← You are here
├── CLAUDE.md                        ← System instructions for Claude
├── DATA_CONTRACT.md                 ← What's yours vs. system layer
│
├── config/
│   └── profile.yml                  ← YOUR budget, mode (rent/buy), radius, preferences
│
├── modes/
│   ├── _shared.md                   ← Scoring logic (system, updatable)
│   ├── _profile.md                  ← YOUR priorities (never overwritten)
│   ├── _profile.template.md         ← Starting template
│   └── *.md                         ← One file per command
│
├── data/
│   ├── listings.md                  ← Master tracker table
│   └── pipeline.md                  ← URL inbox — add listings here
│
├── reports/
│   └── {###}-{address}-{date}.md    ← Individual evaluation reports
│
└── output/
    └── {###}-{address}-*.md         ← Checklists, outreach drafts, negotiation scripts
```

---

## Setup

**Step 1 — Edit `config/profile.yml`**

- `transaction_type`: `rent` or `buy`
- City, preferred neighborhoods
- `budget_max` (rent) or `budget_buy_max` (buy)
- Bedrooms, move-in / handover date
- `must_haves` and `deal_breakers`

**Radius filter** *(optional)*  
Set `center_address` + `radius_km` to restrict listings to within X km of a fixed point (office, school, family, etc.). Listings outside the radius are flagged and penalized in the Location score automatically.

**Step 2 — Customize `modes/_profile.md`** *(recommended)*

Add your neighborhood preferences, noise sensitivity, WFH needs, and negotiation strengths. The more Claude knows, the sharper the evaluations.

**Step 3 — Start searching**

- Paste a URL → instant evaluation
- Add URLs to `data/pipeline.md` → run `/apartment-hunt pipeline` for a batch

---

## Listing Statuses

| Status | When to use |
|--------|-------------|
| `Evaluated` | Report done, no action yet |
| `Viewing Scheduled` | Viewing booked |
| `Viewed` | Viewing done, decision pending |
| `Applied` | Application / offer submitted |
| `Offer Made` | Negotiating terms |
| `Accepted` | Lease signed / purchase agreed 🎉 |
| `Rejected` | Owner declined or listing closed |
| `Passed` | You decided not to pursue |
| `SKIP` | Doesn't meet minimum criteria |

---

## Customization

Tell Claude directly what to change:

- *"Switch to buy mode"* → updates `config/profile.yml`
- *"Set my radius to 3km from 123 Nguyễn Hữu Cảnh"* → updates `config/profile.yml`
- *"Add parking as a must-have"* → updates `config/profile.yml`
- *"I hate main road noise"* → updates `modes/_profile.md`
- *"Add these 10 URLs to the pipeline"* → updates `data/pipeline.md`

---

*Adapted from [career-ops](https://github.com/santifer/career-ops) by santifer.*
