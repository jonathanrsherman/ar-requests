# ar-requests: Return Records A&R Workspace

Owner: Jonathan Sherman. Keep outputs concise, structured and execution ready. Lead with the answer, then supporting detail.

## Style rules
- Do not use quotation marks or em dashes in written responses. Jonathan uses voice notes and finds them distracting.
- Prioritize solutions over restating the problem. Avoid complex or non-action-oriented framing.
- Status and next-step summaries are executive style and low density.
- When asked to tweak part of an existing design or diagram, change only that part. Do not rebuild it.
- Check with Jonathan before sending any outreach or message on his behalf. A draft is never proof of delivery.
- Do not push to main, or commit label resources, without explicit direction.

## Mission and posture (Dec 2026)
- Groover income is the priority, paired with selective creative collaboration.
- Traditional label operations are being deprioritized and wound down in 2027.
- No financing, no advances, and no promises of signing, placement, meetings or camp slots.
- A possible 80/20 artist/label split through The Orchard (distribution) and Cashaer (publishing and sync) is subject to verification.
- Electric Soul Camp Aug 2026 is historical. No future edition is confirmed.
- Older project notes describing 60/40 splits, a 61+ artist roster, or capital deployment are stale.

## Data and metric rules
- Keep legacy go_no_go values. New labels (GO, GO Non-Roster, BORDERLINE GO, NEEDS REVIEW, NEEDS MORE DATA, NO-GO) are for future analysis only. When unsure, use NEEDS MORE DATA or NEEDS REVIEW.
- Sent-message KPI counts only Sent confirmed and Feedback sent confirmed. Drafts are never counted as sent.
- Missing data is unknown, not zero. Lifetime value and earnings show Insufficient data when blank.
- Artist counts are distinct non-blank artist_id within track and artist rows only.
- Compare streaming metrics only like for like. Groover profile KPIs stay separate from record counts.
- record_id is the upsert key. Deduplicate before inserting. Patch existing records in place.

## Privacy rules
- Never commit the private correspondence CSV or any file with emails, contact names, thread text or rights disputes.
- Public exports and dashboards show artist-level fields only. Aggregate other-business correspondence and withhold names of vendors and any youth contacts.
- Unsolicited requests for money, travel, visas or WhatsApp contact get a brief written decline with no engagement. Never copy ID or banking details into any tracker.

## Repo layout
- dashboard/index.html: Demo Submissions Dashboard, a single self-contained HTML file with embedded logos and Chart.js from a CDN. It is large, so read only the sections you need.
- The legacy data lives in const D=[...]. The Dec 19 correspondence data lives in const CR in the second script block.

## Workflow
- Work on a branch and open a pull request. Verify scripts with node --check before committing.
- Brand: Return Records x Sony Music co-brand, SST font with Source Sans 3 as the web fallback.
- Rows with a withheld name are youth contacts or a declined request. Keep them withheld.
- docs/ar-methodology-and-response-playbook.md holds the reply templates.
