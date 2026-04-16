# Mode: auto-pipeline — Full Pipeline

When the user pastes a URL or listing text without a sub-command, run the full pipeline automatically:

1. **Read** `modes/_shared.md` + `modes/listing.md` + `config/profile.yml` + `modes/_profile.md`
2. **Evaluate** the listing (all blocks A-E)
3. **Save report** to `reports/{###}-{address-slug}-{YYYY-MM-DD}.md`
4. **Write TSV** to `batch/tracker-additions/{num}-{address-slug}.tsv`
5. **Update tracker** by running the merge (or writing to TSV for later merge)
6. **If score ≥ 4.0:** Generate viewing checklist to `output/{num}-viewing-checklist.md`
7. **Confirm** to user: report saved, tracker updated, score, recommendation

**Report numbering:** Check `reports/` for existing files. Next number = max existing + 1, zero-padded to 3 digits.

**RULE:** NEVER create a new tracker entry if address already exists in `data/listings.md`. Update the existing row.
