# Mode: negotiate — Negotiation Strategy

Help the user negotiate the best possible deal. Input: listing report number or address + current offered price.

## Step 1 — Context Loading

Read:
- Evaluation report from `reports/` (score, price analysis, comparables)
- Transaction type from `config/profile.yml` (`rent` or `buy`)
- User's negotiation profile from `config/profile.yml` (lease flexibility, strengths, target discount)
- Urgency: does the user need this specific property, or are there alternatives?

## Step 2 — Market Assessment

Use WebSearch to pull current comparable listings (rent) or sales (buy):
- Same neighborhood, same size, same bedrooms
- Current asking prices / sold prices
- How long have comparable listings been on the market?

**Leverage assessment:**
- Price above market → strong negotiating position
- Price at market → modest room, focus on non-price items
- Price below market → thin room; focus on speed and reliability signals

## Step 3 — Negotiation Strategy

### Rent levers

| Lever | Use When | Script |
|-------|----------|--------|
| Long lease | Owner wants stability | "I'd commit to 18/24 months if we can agree on [X]." |
| Quick move-in | Unit has been empty a while | "I can move in [date] — avoiding [N] weeks of vacancy." |
| Income stability | Owner is risk-averse | "Happy to provide proof of income / employment letter." |
| No pets | Owner is cautious | "No pets, no smokers — easy tenancy." |
| Reference | Build trust | "I can provide a reference from my previous landlord." |

### Buy levers

| Lever | Use When | Script |
|-------|----------|--------|
| Quick close / cash | Owner needs fast exit | "I can sign within [N] days / no mortgage contingency." |
| Flexible handover | Owner needs time | "I'm flexible on the handover date." |
| Waive minor repairs | Cosmetic issues only | "I'll take it as-is on the cosmetics if we can meet at [X]." |
| Comparable sales | Price above market | "Recent sales in this building / area average [X]/m² — I'd like to propose [Y]." |

## Step 4 — Scripts

**Rent opening:**
> "I'm very interested. Comparable listings in [neighborhood] are around [X]/month for similar units. Could we agree on [target]? I'm ready to sign a [term] lease immediately."

**Buy opening:**
> "I'd like to move forward. Based on recent sales in the area at roughly [X]/m², I'd propose [total offer]. I'm prepared to sign within [N] days."

**If they won't move on price:**
> "Understood — is there flexibility elsewhere? Perhaps on the deposit, included parking, or a first-month reduction?"

**When to walk:**
If price is above market AND there are alternative listings with similar scores → recommend walking away.

## Step 5 — Output

Save negotiation brief to `output/{num}-{address-slug}-negotiation.md`.

**STOP.** The user conducts the negotiation. Never auto-send anything.

