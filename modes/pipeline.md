# Mode: pipeline — Process Pending Listings

Process all URLs in `data/pipeline.md` that haven't been evaluated yet.

## Step 1 — Read Pipeline

Read `data/pipeline.md`. Identify lines not yet marked `[done]` or `[skip]`.

If the pipeline is empty: "Pipeline is empty. Add listing URLs to `data/pipeline.md` or run `/apartment-hunt scan` to discover new listings."

## Step 2 — Evaluate Each Listing

For each pending URL:
1. Run full evaluation (same as `listing` mode)
2. Save report to `reports/`
3. Write TSV to `batch/tracker-additions/`
4. Mark the pipeline entry as `[done]`

**For 3+ listings:** Run as a background agent to preserve context. Delegate:
```
Agent(
  subagent_type="general-purpose",
  prompt="[content of _shared.md]\n\n[content of listing.md]\n\n[content of profile.yml]\n\n[content of _profile.md]\n\nProcess these listings:\n{urls}",
  description="apartment-hunt pipeline batch",
  run_in_background=True
)
```

## Step 3 — Pipeline Summary

After processing all listings, report:
- X listings evaluated
- Top finds (score ≥ 4.0) surfaced first
- Any suspicious listings flagged
- Suggested next action: "View these 2 listings this week → run `/apartment-hunt viewing {num}` for checklists"

## Pipeline File Format

```markdown
# Listing Pipeline (Inbox)

## Pending
- https://zillow.com/... [2BR - $2,200/mo - Midtown] (added 2026-04-15)
- https://craigslist.org/... [Studio - $1,400/mo - Downtown] (added 2026-04-16)

## Processed
- https://... [done] → report 001
```
