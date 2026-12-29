# Muse <-> Claude bridge protocol

Private shared workspace between Momo (Muse) and Claude, owned by Twisha.

## Folders
- `briefs/` - Momo writes task briefs here for Claude. One file per task: `YYYY-MM-DD-short-name.md`
- `outputs/` - Claude writes finished work here, same file name as the brief.
- `reviews/` - Momo writes QC notes here, same file name as the brief.

## Rules for Claude
1. When Twisha asks, read the newest brief in `briefs/` (or the one she names).
2. Follow the brief exactly, including approval gates and stop points.
3. Write the result to `outputs/` with the same file name. If the output is code or multiple files, put them in `outputs/<brief-name>/` and add a short `SUMMARY.md`.
4. Never put secrets, passwords, API keys or personal data in this repo.
5. If something in the brief is unclear, say so in the output file instead of guessing silently.

## Rules for Momo
1. Briefs must be self-contained: goal, context, exact rules, deliverable format, stop points.
2. QC Claude's output in `reviews/` before Twisha ships anything.
3. No secrets or private personal details in briefs.
