# Mode: viewing — Viewing Preparation

Prepare the user for an upcoming apartment viewing. Input: listing report number or address.

## Step 1 — Load Listing

Read the evaluation report from `reports/`. If not found, ask user to provide listing details.

## Step 2 — Tailored Checklist

Generate a checklist based on the listing's specifics and user priorities from `config/profile.yml`:

### Infrastructure
- [ ] Water pressure (run faucets + shower)
- [ ] Hot water temperature and how quickly it heats
- [ ] Heating system type and age (radiator, forced air, heat pump)
- [ ] AC presence and type (central, window units, split)
- [ ] Boiler / water heater age (ask landlord)
- [ ] Window condition — do they seal properly? Any drafts?
- [ ] Electrical outlets: enough in each room? Any older 2-prong only?

### Connectivity
- [ ] Ask about fiber / cable availability at this address
- [ ] Test mobile signal inside (especially in basement units)

### Noise Check
- [ ] Listen for street noise from inside with windows closed
- [ ] Ask what the neighborhood noise level is like at night / weekends
- [ ] Check for proximity to bars, train/tram tracks, construction sites
- [ ] Knock on a neighbor's door — ask how long they've lived there

### Space & Storage
- [ ] Measure key spaces if dimensions are critical (desk area, bedroom, closet)
- [ ] Check closet depth and storage in kitchen
- [ ] Basement / attic storage available?

### Natural Light
- [ ] Note which direction windows face
- [ ] Is there anything blocking light (building across, tree, awning)?
- [ ] If north-facing in Northern Hemisphere: note the impact

### Common Areas
- [ ] Mailbox — secure? Accessible?
- [ ] Entry security: intercom, camera, key fob?
- [ ] Bike storage: secure indoor space?
- [ ] Trash / recycling setup
- [ ] Laundry: in-unit? In-building (how many machines, always available)?
- [ ] Elevator if above 3rd floor

### Contract & Terms Clarifications

**Rent:**
- [ ] What's included in rent? (utilities, parking, internet)
- [ ] Deposit amount and conditions for return
- [ ] Notice period to vacate
- [ ] Rent increase policy
- [ ] Subletting allowed?
- [ ] Lease start date flexibility?
- [ ] Who handles maintenance?

**Buy:**
- [ ] Title deed status (sổ hồng / sổ đỏ ready?)
- [ ] Any outstanding liens or mortgage on the property?
- [ ] Management / HOA fees per month
- [ ] Handover date and conditions
- [ ] What's included in the sale (fixtures, appliances)?
- [ ] Has the unit been renovated? Permits obtained?

*(Add pet-specific questions if applicable from profile)*

## Step 3 — Red Flags to Watch

Based on listing's weak points from the evaluation report, flag specific things to watch during the viewing.

## Step 4 — Questions to Ask

Top 5 questions to ask the landlord during the viewing, tailored to the listing's gaps.

## Output

Save checklist to `output/{num}-{address-slug}-viewing-checklist.md`.
