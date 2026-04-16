# Mode: tracker — Listings Status Overview

Show the user a summary of all listings they've been tracking.

## Step 1 — Read Tracker

Read `data/listings.md` and `reports/*.md` (headers only).

## Step 2 — Dashboard

Print a summary grouped by status:

### 🔥 Action Needed
Listings with status `Evaluated` where score ≥ 4.0 — these are good leads that haven't been acted on yet.

### 📅 Viewings Scheduled
Listings with status `Viewing Scheduled` — show date if noted.

### 👀 Viewed — Pending Decision
Listings with status `Viewed` — awaiting user decision to apply or pass.

### 📋 Applied
Listings with status `Applied` — waiting on landlord response.

### 🤝 In Negotiation
Listings with status `Offer Made`.

### ✅ Accepted
Listings with status `Accepted` — congratulations notes.

### ❌ Closed
Listings with status `Rejected`, `Passed`, or `SKIP` — collapsed, show count only.

## Step 3 — Alerts

Flag anything time-sensitive:
- High-score listings (`Evaluated`, score ≥ 4.0) with report older than 3 days → "This one might go fast — have you scheduled a viewing?"
- `Applied` listings older than 7 days without update → "No response in [N] days — consider following up"
- `Viewing Scheduled` listings in the past → "Did you view this? Update the status."

## Step 4 — Quick Stats

```
Total evaluated:     X
Currently active:    X (Evaluated + Viewing Scheduled + Viewed + Applied)
Viewings done:       X
Applications out:    X
Average score:       X.X
Top lead:            {address} ({score}/5)
```
