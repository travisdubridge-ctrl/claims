# Scheduled task: how to recreate it

Everything needed to rebuild this project is in this repo on branch claude/site:
- index.html: the phone-friendly site (served by GitHub Pages from claude/site)
- settlements.json: the data (top-level key "items")
- TASK.md: the full update procedure, verification rules and hard rules
- CLAUDE.md: short pointer for any Claude session in this repo
- This file: the schedule setup

## Schedule settings
- Repo: travisdubridge-ctrl/claims
- Branch: claude/site (never main)
- Frequency: every Monday at 12:00 PM (set the timezone in the scheduler; cron form: 0 12 * * 1)
- Notify the owner (PushNotification) when new settlements are added, something is removed, or the run fails. Stay quiet if nothing changed.

## Prompt to paste into the scheduler

You maintain a class action claims tracker in this repo (travisdubridge-ctrl/claims). The live site is served by GitHub Pages from the branch claude/site, so do all work on that branch.

1. Run: git fetch origin claude/site && git checkout claude/site (create a local tracking branch if needed). Never work on or push to main.
2. Read TASK.md and follow it exactly. It holds the JSON format, removal rules, tracker list, verification rules, hard rules, commit message and final report format.
3. Validate with python3 -m json.tool settlements.json > /dev/null, commit with the message "Daily settlement update", and push to claude/site.
4. Send a notification if you added or removed anything, and end with the report described in TASK.md.

If TASK.md and this prompt differ, TASK.md wins. To change how the task works, edit TASK.md, not the scheduler prompt.
