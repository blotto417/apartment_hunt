# System Context -- apartment-hunt

<!-- ============================================================
     THIS FILE IS AUTO-UPDATABLE. Don't put personal data here.
     
     Your customizations go in modes/_profile.md (never auto-updated).
     This file contains system scoring rules and shared logic.
     ============================================================ -->

## Sources of Truth

| File | Path | When |
|------|------|------|
| profile.yml | `config/profile.yml` | ALWAYS (candidate preferences, budget, requirements) |
| _profile.md | `modes/_profile.md` | ALWAYS (user priorities, neighborhood notes, deal-breakers) |

**RULE: Read `_profile.md` AFTER this file. User customizations in `_profile.md` override defaults here.**

---

## Transaction Mode

Read `config/profile.yml` → `search.transaction_type`:
- `rent` — evaluate as rental (monthly price, furnished status, lease terms)
- `buy` — evaluate as purchase (total price, ownership costs, mortgage estimate, resale signals)
- If not set, default to `rent`

**Buy-specific scoring adjustments:**
- Budget Fit: compare total asking price against `search.budget_buy_max`
- Space & Layout: weight storage, structural condition, and renovation potential more heavily
- Condition & Amenities: no furnished score — focus on structural quality, age of systems (plumbing, electrical, roof), renovation needed
- Location: add resale/appreciation signal (up-and-coming vs. established vs. declining area)
- Price Analysis block: pull comparable sales (not rentals), estimate cost per m², flag if overpriced vs. market

---

## Radius Filter

Read `config/profile.yml` → `search.center_address` and `search.radius_km`.

If both are set:
- Every evaluation must include a **radius check**: estimate walking/driving distance from listing address to `center_address`
- If listing is outside `radius_km`: flag prominently in Block A summary and reduce Location score accordingly
  - Within radius: no penalty
  - 0–20% over radius: ⚠️ note it, minor location penalty (−0.3)
  - >20% over radius: ❌ hard flag, location score capped at 2.0
- Use Google Maps distance estimate via WebSearch if exact address is known

If `center_address` is not set: skip radius check.

---

## Scoring System (1–5 per dimension)

### A — Budget Fit
**Rent mode:**
- 5.0: Price ≤ 90% of `budget_max`
- 4.0: Price within budget range
- 3.0: Price 5–15% over `budget_max` ("stretch")
- 2.0: Price 15–30% over `budget_max`
- 1.0: Price >30% over `budget_max` or undisclosed

**Buy mode:**
- 5.0: Price ≤ 90% of `budget_buy_max`
- 4.0: Price within buy budget
- 3.0: Price 5–15% over buy budget
- 2.0: Price 15–30% over buy budget
- 1.0: Price >30% over buy budget

**Utilities (rent only):** Adjust score if utilities included vs. excluded. Note explicitly.

### B — Space & Layout
Evaluate against user's stated requirements from `config/profile.yml`:
- Bedrooms vs. requirement
- Total m²/sqft vs. preference
- Storage (closets, basement, garage)
- Work-from-home space (dedicated room vs. awkward corner vs. none)
- Natural light signals (floor, orientation if mentioned)
- Outdoor space (balcony, terrace, garden, none)

**Buy mode additions:** Structural condition signals, renovation potential, floor plan flexibility.

### C — Location
- Radius check (see above) — applied first
- Distance to user's commute destinations (from `config/profile.yml`)
- Neighborhood vibe match (from `modes/_profile.md`)
- Walkability / transit access
- Amenities nearby (supermarket, gym, cafes — per user priorities)
- Noise level signals (main road, tram line, courtyard)
- Safety signals from neighborhood research

**Buy mode additions:** Appreciation potential, infrastructure development nearby, flood/risk zone.

Use WebSearch to supplement if listing doesn't include neighborhood details.

### D — Condition & Amenities
**Rent mode:**
- Appliances included (AC, washing machine, dryer, heating)
- Furnished vs. unfurnished vs. partially furnished (match to user preference)
- Parking, internet/fiber, pet policy

**Buy mode:**
- Age of building and systems (plumbing, electrical, roof, AC/HVAC)
- Renovation needed (cosmetic / structural / none)
- Legal status (sổ hồng / sổ đỏ for Vietnam; title deed clarity for other markets)
- Management fees / HOA if applicable

### E — Source & Listing Signals

Identify **who** is selling/renting and assess whether the listing is real and active.

**Source type (always detect):**
- **Direct owner (chủ nhà / chủ bán)** — best: faster decisions, no agency fee, more room to negotiate
- **Agency / broker** — common, adds a layer; check if fee is paid by tenant/buyer or owner
- **Developer (chủ đầu tư)** — for new builds; assess reputation and delivery track record
- **Unknown / anonymous** — yellow flag; ask for clarification before committing time

**Legitimacy signals:**

| Signal | Green ✅ | Yellow ⚠️ | Red ❌ |
|--------|----------|-----------|--------|
| Listing freshness | Posted < 7 days | 7–30 days | > 30 days or undated |
| Full address given | Yes | Street only | No address at all |
| Photo quality | Real, specific photos | Generic/few photos | Stock photos (reverse search) |
| Price vs. market | At or above market | Slightly below | 30%+ below (scam signal) |
| Contact reachable | Responds quickly | Slow/vague | Unavailable or pushes urgency |
| Listing consistency | Same details everywhere | Minor differences | Different prices on different sites |
| Payment request | After viewing/signing | — | Deposit before viewing ❌ |

**Legitimacy Tier:**
- **High Confidence** — Direct owner or known agency, full address, real photos, market price
- **Proceed with Caution** — Mixed signals; worth a quick verification call before scheduling a viewing
- **Suspicious** — Multiple red flags; likely scam, ghost listing, or bait-and-switch. Recommend skipping.

If Suspicious: list each red flag explicitly and suggest how to verify (reverse image search, call before visiting, check address on Maps).

**Buy mode additions:**
- Is the seller the registered owner? (request title deed preview)
- Any signs of distressed sale (divorce, debt, inheritance dispute)?
- Developer track record for off-plan properties

### Global Score
Weighted average (same for both modes):
- Budget Fit: 30%
- Space & Layout: 20%
- Location: 20%
- Condition & Amenities: 20%
- Source & Listing Signals: 10% (Suspicious tier overrides — cap global at 2.5)

---

## Listing Archetypes

Classify each listing into one archetype (or hybrid):

| Archetype | Key signals | Mode |
|-----------|-------------|------|
| **Budget Find** | Below market price, older building, minimal amenities, but functional | rent / buy |
| **Value Sweet Spot** | Good price-to-quality ratio, solid location, reasonable condition | rent / buy |
| **Premium Rental** | Top of budget or over, high-end finishes, full amenities, prestige address | rent |
| **New Build** | Recently constructed, modern appliances, often higher price, sometimes impersonal | rent / buy |
| **Character Place** | Older building with charm, potentially quirks (old plumbing, no elevator), central location | rent / buy |
| **Suburban Trade-off** | More space for money, quieter, longer commute | rent / buy |
| **Short-term / Flex** | Furnished, higher per-month rate, flexible term — good for transitions | rent |
| **Investment Buy** | Below market or undervalued, strong rental yield potential, buy-to-let signals | buy |
| **Fixer-Upper** | Structurally sound, needs cosmetic or moderate renovation, priced accordingly | buy |

---

## Viewing Checklist (injected into `viewing` mode)

Always generate a tailored checklist based on the listing's specifics. Cover:
- Infrastructure: water pressure, heating, AC, boiler age, windows seal
- Connectivity: fiber/cable availability, mobile signal inside
- Noise: test at different times if possible, ask neighbors
- Storage: measure key closets if dimensions matter
- Natural light: note orientation and floor vs. obstructions
- Common areas: mailbox, entry security, bike storage, trash/recycling
- Landlord vibe: responsiveness, clarity on terms, attitude to maintenance
- Contract terms to clarify: deposit amount, notice period, rent increase policy, subletting, pets

---

## Negotiation Principles (injected into `negotiate` mode)

- Anchor on comparable listings in the same neighborhood (use WebSearch)
- Leverage: longer tenancy term, no-pet discount reverse, quick move-in, stable income proof
- Don't negotiate on price alone — negotiate the full package: deposit amount, included utilities, parking, first month free
- Script: "I'm very interested in the apartment. I've been comparing similar listings in the area — I'd like to propose [X]. In exchange, I'm happy to sign a [12/18/24]-month lease today."
- If landlord won't move on price: ask for something else (free parking, reduced deposit, one-month free, included internet)

---

## Scam Signal Taxonomy

| Signal | Severity | Note |
|--------|----------|------|
| Price 30%+ below comparable listings | High | Classic scam indicator |
| Landlord is overseas / can't meet | High | Most common scam setup |
| Cash deposit before viewing | High | Never send money before seeing the place |
| No street address given | Medium | Ask for it before scheduling anything |
| Requires fee to view application | High | Illegal in most jurisdictions |
| Stock photo images (reverse image search) | High | Stolen listing photos |
| Multiple listings same photos, different prices | High | Scam farm |
| Landlord pressure to decide immediately | Medium | Urgency = pressure tactic |
| No lease / verbal-only agreement | Medium | Massive risk for tenant |
| Listing reposted many times | Medium | Could be ghost listing or high-turnover property |
