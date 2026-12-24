# A&R Copilot dashboard methodology

Extracted from the December 19, 2026 ChatGPT migration guide. The row snapshot preserves schema and metrics but omits direct contacts, private correspondence, rights detail and links.

## 5. CSV data dictionary

One row represents a distinct track submission, artist inquiry or consolidated correspondence topic. Multiple rows may concern one artist, contact or organization.

| Field | Description and usage |
|---|---|
| record_id | Stable unique row ID; primary key for merge/upsert. Preserve it on subsequent updates. |
| artist_id | Normalized artist/organization identity key; may link multiple tracks. Not a verified legal entity identifier. |
| record_type | Broad track, artist, vendor, collaborator, camp, industry, rights or other correspondence classification. |
| artist_or_organization | Artist/band, organization or relevant entity name. |
| contact_name | Individual(s) or representative(s) when supplied. |
| email | Contact address(es) when supplied; may contain multiple semicolon-separated values or curator contacts. Treat as private. |
| track_title | Specific song or recording/version title, when known. Some rights records also reference a track. |
| project_title | Album, EP, broader project or other named context, if provided. |
| genre | Supplied or supportable musical category; may contain multiple semicolon-separated categories. |
| location | Supplied artist or organization location; leave uncertain residence blank. |
| source | Groover, email, combined source, PitchCurator or other channel. |
| release_date | Explicit release date in ISO format YYYY-MM-DD; blank if not established. |
| release_status | Released/unreleased when supplied or supported by a stated release date; not platform-independent verification. |
| last_known_correspondence_date | Date of known communication where available; not inferred from relative timestamp. |
| correspondence_status | Evidence-based workflow status; draft statuses remain unverified. |
| ar_disposition | Current qualitative operating stage. |
| go_no_go | Legacy decision field; primarily Undecided in this snapshot. |
| confirmed_outreach | Yes or Unknown flag for evidence of earlier engagement/action; not equivalent to latest sent status. |
| response_summary | Consolidated summary of draft/reply/feedback, not necessarily exact wording. |
| response_history_basis | Provenance/qualification of summary and evidence. |
| context_and_metrics | Artist pitch, project context, metrics, reported dates, team and narrative detail. |
| monthly_listeners_spotify | Reported Spotify monthly listener count; numeric when a single value was supplied. |
| reported_stream_count | Reported stream quantity, with scope in next field; not necessarily artist-wide. |
| reported_stream_scope | Track/catalog/album/platform and timeframe associated with stream figure. |
| reported_social_followers | Reported follower quantity, not necessarily unique across multiple platforms. |
| reported_social_scope | Platform(s), time or scope of reported social metrics. |
| current_distributor | Existing/historical distributor or business arrangement as provided; verify current facts. |
| rights_and_clearances | Ownership, licensing, exclusivity, splits, samples, covers, AI disclosure and other unresolved risks. |
| music_or_profile_url | Supplied track, artist, catalog or profile URL when available. |
| social_url | Supplied relevant social profile link. |
| next_action | Practical follow-up recommendation, not necessarily a user-approved task. |
| related_record_id | Link to another row for an alternate version, repeated conversation or related submission. |
| estimated_lifetime_value_usd | Reserved for documented valuation estimates; all rows intentionally blank. |
| estimated_earnings_potential_usd | Reserved for documented potential earnings estimates; all rows intentionally blank. |
| as_of_date | Row's extraction/update snapshot date. Original 191 rows retain Dec 16; three new rows have Dec 19. |

### Identifier and merge conventions

Existing IDs take precedence. For newly created rows, the original export used a deterministic convention:
- Normalize names/titles by converting Unicode to ASCII-compatible text, lowercase, remove non-alphanumeric characters.
- artist_id = ART- plus the first 12 hex characters of SHA-1 of the normalized artist name.
- record_id = RR- plus the first 12 hex characters of SHA-1 of normalized artist name + "|" + normalized track title + "|" + original record type.
- Preserve existing IDs even if the visible entity/title is later corrected. Do not silently merge two different artists with the same normalized name. Use review or a stable disambiguation key for collisions.
- For entities lacking a known artist name, blank artist_id is acceptable. Preserve existing related_record_id links and distinguish alternate recordings, remixes or materially distinct versions.
- Do not deduplicate all rows based on artist_id alone; one artist can have multiple submissions. The record_id is the upsert key.

The data is UTF-8 CSV with one header row, escaped/quoted cells, 35 columns and 194 records. Missing data are empty fields. The original 191 rows were unchanged, three new rows appended, unique record IDs and linked record references validated, and the saved file parsed back successfully.

---

## 6. Dashboard implementation in Claude Design

Build an internal dashboard with clear source filters and metric definitions. Do not require external integrations to open or use the exported dataset. If an existing dashboard is already present, preserve its layout and historical records while adding this current data.

### Suggested dashboard views

1. **Overview:** total records, distinct track submissions, distinct artist IDs, Groover-related records, follow-ups, explicit direct sends, and missing data coverage. Show the latest separately supplied Groover profile snapshot.
2. **A&R pipeline:** disposition and decision breakdown, track list, genre, release status, source and location filters.
3. **Artist detail:** linked tracks, contact, supplied metrics and scope, historical response summary, rights notes, next action and existing relationships.
4. **Catalog and rights:** ownership/clearance gaps, existing distributors/publishers, submitted audio/release metadata, linked versions, open claim or contract questions.
5. **Commercial opportunity:** distribution, publishing, sync, representation, live/camp or vendor opportunities described qualitatively; no fabricated valuations or revenue.
6. **Correspondence queue:** outstanding reviews, confirmed prior follow-ups, inferred next action, user-directed decisions, drafts awaiting approval.
7. **Industry and creative relationships:** vendor, collaborator, artist referral, venue and camp leads kept separate from roster counts.

### Metric definitions and calculation rules

- Total records = count distinct record_id.
- Track submissions = count records with record_type = Track submission. For distinct works, reconcile alternate versions separately; not every track-title row is a distinct composition.
- Artist count = distinct nonblank artist_id filtered to track and artist correspondence. Do not count vendors or all record rows as artists.
- Genres = normalize and tokenize multi-value genres carefully; keep Unknown as a separate data-quality bucket, and disclose that multi-genre counts may sum above the number of records.
- Geography = use supplied locations, not inferred residence. Separate Unknown.
- Groover records = source includes Groover. Separate the lifetime dashboard KPI from the records in this file.
- Sent-message KPI = correspondence_status equals Sent confirmed or Feedback sent confirmed, with row-level verification; other activity indicators should be reported separately. Never treat a draft as sent.
- Streaming/follower analytics = compare like-for-like scopes and avoid double-counting artist-level metrics across tracks.
- Lifetime value and earnings potential = no values supplied. Display “Insufficient data” and coverage, not $0. If creating estimates later, make assumptions explicit and separate scenarios from observed results. Never imply a forecast is actual revenue.
- Deal/rights status = distinguish proposal, documentation received, agreement under review, signed, delivered, distributed and rights confirmed. Add these as future verified fields rather than deriving them from warm language in drafts.
- Date filters = use release date, correspondence date or as_of_date according to the dashboard view. Unknown dates must not be assigned to a fake default or interpreted as the end of a period.

### Suggested future enhancements

Maintain an append-only correspondence activity log in addition to the existing consolidated master CSV. Potential fields: activity_id, record_id, activity_type, direction, date, channel, message_excerpt, sent_confirmation, feedback_outcome and evidence. This would permit actual response-volume trends, time-to-reply calculations, and conversion analysis without conflating repeated messages and artists. The current table cannot reliably calculate those measures.

If Groover revenue becomes an active KPI, create a separate authenticated payout ledger: date, submissions completed, credit denomination, payout amount, fees, currency, net receipts and evidence. Do not imply the current CSV is that ledger.

---

