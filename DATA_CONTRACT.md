# Data Contract — apartment-hunt

## User Layer (NEVER auto-updated)

These files contain YOUR data. They will never be touched by system updates.

| File | Purpose |
|------|---------|
| `config/profile.yml` | Your budget, requirements, commute, lifestyle preferences |
| `modes/_profile.md` | Your priorities, neighborhood notes, negotiation strategy |
| `data/listings.md` | Your listings tracker |
| `data/pipeline.md` | Your inbox of pending URLs |
| `reports/*.md` | Your evaluation reports |
| `output/*.md` | Your drafts (outreach emails, viewing checklists, negotiation scripts) |

## System Layer (can be updated)

| File | Purpose |
|------|---------|
| `modes/_shared.md` | Scoring logic, archetypes, scam taxonomy |
| `modes/*.md` | Mode instructions |
| `CLAUDE.md` | System documentation |
| `templates/*` | Report templates |
| `DATA_CONTRACT.md` | This file |

**THE RULE:** All customization goes in `config/profile.yml` or `modes/_profile.md`. Never put personal data in system-layer files.
