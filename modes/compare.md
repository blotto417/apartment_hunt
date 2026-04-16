# Mode: compare — Side-by-Side Comparison

Compare 2–5 listings the user provides. Input can be:
- Report numbers from `reports/` (e.g., "compare 001, 003, 005")
- URLs or listing text pasted directly

## Step 1 — Load Listings

For each listing:
- If report number: read `reports/{num}-*.md`
- If URL/text: run a quick evaluation (same as `listing` mode) without saving a new report

## Step 2 — Comparison Table

| Dimension | Listing 1 | Listing 2 | Listing 3 |
|-----------|-----------|-----------|-----------|
| Address | | | |
| Price/month | | | |
| Size | | | |
| Bedrooms | | | |
| Score: Budget Fit | | | |
| Score: Space | | | |
| Score: Location | | | |
| Score: Condition | | | |
| Score: Legitimacy | | | |
| **Global Score** | | | |
| Commute (main destination) | | | |
| Key pros | | | |
| Key cons | | | |

## Step 3 — Recommendation

Rank the listings and explain the trade-offs:
1. **Top pick:** Why it wins overall
2. **Runner-up:** What it's better at, when to choose it instead
3. **Pass:** Why the others don't stack up

Tailor the recommendation to the user's stated priorities from `modes/_profile.md` — don't just rank by global score if location is their #1 priority.
