# Mode: scan — Discover New Listings

Search for new listings matching the user's criteria across platforms.

## Configuration

Read `config/profile.yml` for:
- `search.transaction_type` (`rent` or `buy`)
- `search.city` and `search.neighborhoods_preferred`
- `search.budget_max` (rent) or `search.budget_buy_max` (buy)
- `search.bedrooms`
- `search.center_address` + `search.radius_km` (if set, filter results to radius)

## Search Strategy

### Level 1 — Platform Search (Playwright, most reliable)

Navigate major platforms and extract listings matching criteria.

**Vietnam platforms (rent & buy):**
- Mogi.vn, Batdongsan.com.vn, Homedy.com, Chotot.com
- Facebook groups: "[city] thuê nhà/mua nhà" (rent) or "[city] mua bán bất động sản" (buy)

**International (adapt to `search.city`):**
- US/Canada: Zillow, Realtor.com (buy), Apartments.com (rent)
- Europe: Idealista, Immobilienscout24, SeLoger, Rightmove, Funda
- Southeast Asia: PropertyGuru, 99.co, DDProperty

Filter by:
- Transaction type: for sale (buy) vs. for rent
- Location: preferred neighborhoods or within radius of `center_address`
- Price: ≤ `budget_max` (rent) or ≤ `budget_buy_max` (buy)
- Bedrooms: matches requirement

### Level 2 — WebSearch (complementary)

```
site:mogi.vn "[city]" "[X] phòng ngủ" "bán" OR "thuê" "[price range]"
```

Adapt query for transaction_type: use "bán" / "for sale" for buy, "thuê" / "for rent" for rent.

### Radius Filtering

If `center_address` and `radius_km` are set:
- For each result, estimate distance to `center_address`
- Exclude listings clearly outside `radius_km` before adding to pipeline
- Note estimated distance in the pipeline entry

## Dedup

Before adding to pipeline, check `data/pipeline.md` and `data/listings.md` for existing entries with the same URL or address. Skip duplicates.

## Output

New listings found → append to `data/pipeline.md`:
```
- {URL} [{title} - {price} - {neighborhood} - ~{X}km from center] (found {date})
```

Report back:
- N new listings added to pipeline
- List of new finds with quick preview
- "Run `/apartment-hunt pipeline` to evaluate them."
