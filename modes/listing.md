# Mode: listing — Full Evaluation A-D

When the user pastes a listing URL or text, deliver all 4 blocks:

## Step 0 — Mode & Radius Detection

**Transaction mode:** Read `config/profile.yml` → `search.transaction_type` (`rent` or `buy`). Adjust scoring throughout accordingly (see `_shared.md`).

**Radius check:** If `search.center_address` and `search.radius_km` are set, compute distance from this listing to the center address. Flag immediately if outside radius.

**Listing verification:** If a URL is provided:
1. Use `browser_navigate` + `browser_snapshot` to verify the listing is still active
2. Extract: address, price, size, bedrooms, available/handover date, contact info
3. Note if listing is closed or redirects to generic page → stop and inform user

**Archetype detection:** Classify the listing (see `_shared.md` archetypes table).

---

## Block A — Listing Summary

Table with:
- Transaction type (Rent / Buy)
- Archetype detected
- Address / neighborhood
- **Radius status** (within / outside — with distance if center_address is set)
- Price (monthly rent OR total purchase price)
- Size (m² or sqft)
- Bedrooms / bathrooms
- Furnished status (rent) / Condition (buy)
- Available date / Handover date
- TL;DR in 1 sentence

---

## Block B — Requirements Match

Read `config/profile.yml` and `modes/_profile.md`.

Create a table mapping each user requirement to what the listing offers:

| Requirement | Listed Info | Match |
|-------------|-------------|-------|
| Budget | ... | ✅ / ⚠️ / ❌ |
| Bedrooms | ... | ✅ / ⚠️ / ❌ |
| Radius | ... | ✅ / ⚠️ / ❌ |
| Must-haves (e.g. balcony) | ... | ✅ / ⚠️ / ❌ |
| Deal-breakers | ... | ✅ / ⚠️ / ❌ |
| ... | ... | ... |

**Gaps section:** For each ❌ or ⚠️:
1. Is it a hard blocker or a nice-to-have?
2. Can it be worked around?
3. What to clarify before viewing

---

## Block C — Location & Commute

Use WebSearch + listing info to assess:
- **Radius status** (if set): distance to center address, within/outside bounds
- Commute to user's destinations (from `config/profile.yml`) — estimated time by preferred transport
- Neighborhood character (vibe, noise level, walkability)
- Nearby: supermarket, transit, gym, cafes — per user priorities
- Any known issues with the street / building (construction, flood zone, etc.)

**Buy mode additions:**
- Area appreciation trend (up-and-coming / stable / declining)
- Infrastructure or development projects nearby
- Flood zone / legal risk signals

---

## Block D — Condition & Price Analysis

### Condition

**Rent mode:**
- Furnished status (fully / partial / unfurnished)
- AC, washing machine, heating, hot water
- Elevator, parking, security, internet

**Buy mode:**
- Building/unit age and systems condition (plumbing, electrical, AC/HVAC)
- Renovation needed: none / cosmetic / moderate / structural
- Legal status clarity (title deed, sổ hồng/sổ đỏ, ownership disputes)
- Management fees / HOA / maintenance costs

### Price Analysis

Use WebSearch for comparables in the same neighborhood:
- Current market range for similar size/type
- Is this listing priced at market, above, or below?
- **Rent:** estimate total monthly cost including utilities if not included
- **Buy:** estimate cost per m², compare to area average; if financing: rough monthly payment estimate at prevailing rates

Table with comparables and sources cited.

---

## Block E — Source & Listing Signals

Identify who is listing the property and assess whether it is real and active (see `_shared.md` — Source & Listing Signals section).

- **Source type:** Direct owner / Agency / Developer / Unknown
- Listing freshness, full address given, photo quality
- Price vs. market, contact reachability, listing consistency
- Any scam signals

**Legitimacy Tier:** High Confidence / Proceed with Caution / Suspicious

If Suspicious: list each red flag and how to verify before proceeding.

---

## Score & Recommendation

| Dimension | Score | Notes |
|-----------|-------|-------|
| Budget Fit | X.X | |
| Space & Layout | X.X | |
| Location | X.X | *(radius penalty if outside bounds)* |
| Condition & Amenities | X.X | |
| Source & Signals | X.X | |
| **Global** | **X.X** | |

**Recommendation:**
- 4.5+: "Schedule a viewing immediately."
- 4.0–4.4: "Worth viewing — here's what to check."
- 3.5–3.9: "Decent but not ideal — view only if pickings are slim."
- Below 3.5: "I'd skip this one. Here's why."

---

## Output Files

1. Save report to `reports/{###}-{address-slug}-{YYYY-MM-DD}.md`
2. Write TSV entry for `data/listings.md`
3. If score ≥ 4.0, generate viewing checklist in `output/{num}-{address-slug}-viewing-checklist.md`
