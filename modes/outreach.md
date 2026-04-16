# Mode: outreach — Contact Landlord / Agent

Draft an outreach message for a specific listing. Read the listing report from `reports/` or have the user provide details.

## Step 1 — Context

Read from report or user input:
- Listing address and price
- Landlord / agency name (if known)
- Platform where listed (Zillow, Craigslist, Facebook Marketplace, direct, etc.)
- Any specific questions from the user

## Step 2 — Draft Message

Tailor to the platform and relationship:

**For direct landlord (informal):**
> Hi [Name], I came across your listing for [address] at [price]/month. I'm very interested — the [key feature] is exactly what I'm looking for.
> 
> A bit about me: [1-2 sentences from profile — stable income, long-term renter, no pets / whatever fits].
>
> Would it be possible to schedule a viewing this week? I'm available [suggest 2-3 time slots].
>
> A couple of quick questions: [list 2-3 clarifying questions].
>
> Looking forward to hearing from you. — [Name]

**For agency (formal):**
More formal tone, emphasize reliability and qualification. Include income/employment signal if appropriate.

**Clarifying questions to include (pick 2-3 most relevant):**
- Is [specific amenity] available / included?
- What's the lease term minimum?
- Are utilities included?
- Is the price negotiable for a longer lease?
- Pet policy (if applicable from profile)
- What's the process for applying?

## Step 3 — Save Draft

Save to `output/{num}-{address-slug}-outreach-{YYYY-MM-DD}.md`.

**STOP before sending.** The user reviews and sends. Never auto-send.
