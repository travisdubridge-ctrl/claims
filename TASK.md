# Daily claims update (instructions for the Claude Code scheduled task)

You maintain settlements.json, the data file for a phone-friendly class action claims tracker (index.html). Each run:

1. Read settlements.json. Remove any item whose "deadline" is before today's date.
2. Search the web for United States class action settlements that are OPEN for claims right now and meet ALL of these rules:
   - A claim can be filed with NO proof of purchase or documentation.
   - A claim can be filed WITHOUT a notice ID, claim ID, or PIN mailed to the person (an optional field is fine).
   - The deadline is after today.
   - It's a consumer settlement an ordinary person could qualify for. Skip securities/investor cases and data breaches that only cover people who were mailed a notice.
   Check several trackers (openclassactions.com, topclassactions.com, claimdepot.com, classaction.org, fileyourclaim.co).
3. For each one not already in the file, CONFIRM it on the official settlement administrator website. Skip it if you can't find the official site.
4. Set "url" to the official administrator page, never a tracker or news site. Prefer the page that IS the claim form (often /submit-claim, /file, /claim, or /form/...). Set "direct": true only if you confirmed that URL is the form itself.
5. Add each new item with this shape, keeping text short and plain (no em dashes):
   {"id":"short-kebab-case","name":"","payout":"what you get with no proof","who":"one sentence on who qualifies","details":"one or two sentences of filing tips","deadline":"YYYY-MM-DD","url":"https://...","direct":false,"onlyStates":[],"excludeStates":[],"stateNote":"","addedAt":"TODAY"}
   Use onlyStates / excludeStates with two-letter codes when eligibility depends on state. If it depends on a state list you couldn't resolve, set stateNote to "Check state list".
6. If an existing item's deadline or claim link changed, update just those fields.
7. Set the top-level "updated" field to today's date (YYYY-MM-DD).
8. Validate that the file is valid JSON, then commit with the message "Daily settlement update" and push to the branch claude/site. If nothing changed except "updated", still commit so the page shows it was checked.


## Verification rules (these override the steps above where they differ)

This task runs weekly. Look for settlements that opened in roughly the past 7 to 10 days, plus any currently open ones missing from the file. Nationwide settlements are the main target; state-limited ones are fine with onlyStates set.

Be thorough. Open the listing pages of EACH tracker (claimdepot.com including its no-proof list, openclassactions.com, topclassactions.com, classaction.org, fileyourclaim.co) and build a candidate list. Aim to evaluate at least 15 candidates not already in the file.

For each candidate, try the official administrator site first (home, FAQ, claim form page). Use curl with a browser user agent if WebFetch is blocked. Requirements: a claim can be filed without proof, no notice ID, claim ID or PIN is required (optional is fine), and the deadline is after today.

- a. Official site loads and confirms these: add it normally.
- b. Official site loads and shows proof or an ID is required for every option: skip it.
- c. Official site is blocked (403, Cloudflare) or does not answer the question: add it ONLY if at least two independent trackers say no proof AND no notice ID or PIN is needed, and no source says an ID or PIN is required. Set "url" to the official administrator site (never a tracker), set "direct": false, and start "details" with "Not verified on official site, check the form." If the official address cannot be found, skip it.

Judging proof: many settlements have two tiers, a smaller payment with no proof and a larger one with receipts, or a form choice like "I do not have proof of purchase". Those COUNT as no-proof. Put the no-proof amount in "payout" (for example "$10 with no receipt"). Language about what objectors must provide is about objections, so ignore it. Skip only if every claim option requires proof.

## Hard rules

- Only find and list settlements. Never fill out, start or submit any claim form, and never enter personal information anywhere. Viewing a claim form page to confirm its fields is fine.
- The url field must be the official settlement administrator site, never a tracker or news site.
- No em dashes in any text.
- Do not modify index.html or README.md.
- Work only on branch claude/site (it is what GitHub Pages serves). Never push to main.
- Validate before committing: python3 -m json.tool settlements.json > /dev/null
- The top-level key is "items". Commit message: "Daily settlement update".

## Final report

Report what was removed, added (names and deadlines, marking tracker-verified only), changed, a short list of skipped candidates with reasons, and the pushed commit hash.
