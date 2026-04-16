# Mode: neighborhood — Deep Neighborhood Research

Research a neighborhood in depth. Input: neighborhood name or full address.

## What to Research

1. **Character & Vibe**
   - Residential vs. mixed-use vs. commercial
   - Demographic profile, community feel
   - Gentrification stage (up-and-coming, established, declining)
   - Known for: nightlife, families, students, expats, etc.

2. **Safety**
   - Crime data if publicly available (WebSearch: "[neighborhood] crime statistics [year]")
   - User reviews on Google Maps, Reddit, local forums
   - Anything the user should know before viewing

3. **Commute from this neighborhood**
   - To each destination in `config/profile.yml`
   - By each transport mode the user uses
   - Peak-hour estimates where available

4. **Day-to-day walkability**
   - Nearest supermarket (walking distance)
   - Nearest transit stop (bus/metro/tram, walking distance)
   - Gym, cafes, restaurants, pharmacy
   - Parks / outdoor space

5. **Noise & Environment**
   - Main roads, tram lines, train tracks nearby
   - Nightlife noise (bars, clubs)
   - Construction projects in the area
   - Flood zone / environmental risks

6. **Market Context**
   - Average rent for the user's target size in this neighborhood
   - Trend: rents rising / stable / falling
   - How competitive is this market (days on market, vacancy)

## Output

A structured neighborhood brief saved to `reports/neighborhood-{slug}-{YYYY-MM-DD}.md`. Under 600 words. End with:
- ✅ Good fit if: [specific conditions from user profile]
- ⚠️ Hesitate if: [specific concerns]
- ❌ Avoid if: [hard blockers]
