# Muse <-> Claude bridge protocol

Private shared workspace between Momo (Muse) and Claude, owned by Twisha.

## Folders
- `briefs/` - Momo writes task briefs here for Claude. One file per task: `YYYY-MM-DD-short-name.md`
- `outputs/` - Claude writes finished work here, same file name as the brief.
- `reviews/` - Momo writes QC notes here, same file name as the brief.

## Video lane (In This Town Roblox videos)
- MP4s never go in this repo. Claude saves the finished MP4 to Twisha's Google Drive folder `Claude/Roblox`, file name matching the brief name, e.g. `2026-12-29-red-door.mp4`.
- Approval gate: Claude shows Twisha the rendered video first and waits. Only after Twisha approves that video in the Claude chat does Claude save the MP4 to Drive `Claude/Roblox` and write the outputs file. No approval, no Drive upload.
- Claude then writes `outputs/<brief-name>.md` starting with the line `STATUS: APPROVED`, plus: Drive file name, title, description, pinned comment question, duration, and anything Twisha should check.
- Twisha's approval in Claude plus `STATUS: APPROVED` is Momo's signal to post: Momo fetches the MP4 from Drive, QCs it, schedules it on the In This Town YouTube channel, and pins the question comment after it goes live.
- If Twisha asks for changes instead, Claude revises and shows her again. Nothing goes to Drive or YouTube until she approves.

## Rules for Claude
1. When Twisha asks, read the newest brief in `briefs/` (or the one she names).
2. Follow the brief exactly, including approval gates and stop points.
3. Write the result to `outputs/` with the same file name. If the output is code or several files, put them in `outputs/<brief-name>/` and add a short `SUMMARY.md`.
4. Never put secrets, passwords, API keys or personal data in this repo.
5. If something in the brief is unclear, say so in the output file instead of guessing silently.

## Rules for Momo
1. Briefs must be self-contained: goal, context, exact rules, deliverable format, stop points.
2. QC Claude's output in `reviews/` before Twisha ships anything.
3. No secrets or private personal details in briefs.

## Drive size limit (learned 2026-12-29)
- Claude's Google Drive connector refuses uploads over about 7 MB. A 17 MB EP09 was refused; nothing reached Drive.
- Claude: encode approved Shorts to stay under 7 MB without visible quality loss where possible (H.265/HEVC or AV1, 720x1280, CRF tuned, audio AAC 128k). Test quality on dark/rain scenes before uploading; if it looks soft, do not degrade it.
- If the file cannot get under 7 MB cleanly: keep the original quality, tell Twisha to download it from the Claude chat and send it to Momo or upload it to Drive Claude/Roblox herself, and still write the outputs file with STATUS: APPROVED noting the manual transfer.
- Never silently upload a degraded copy.
