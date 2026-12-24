---
name: cover-letter-builder
description: >
  Build a customized, exactly-formatted DOCX + PDF cover letter for Jonathan Sherman from any job
  description. ALWAYS use this skill when Jonathan provides a job description (JD), job posting,
  job link, or asks to "write a cover letter", "draft a cover letter", "make me a cover letter",
  "apply for this role with a cover letter", "tailor a cover letter for", "cover letter for [Company]",
  or any request to produce a cover letter for a specific opening. The skill parses the JD for
  keywords, deliverables, and responsibilities; drafts a 250–300 word body tailored to the role;
  fills in the company name, address, attention line, and current date; and outputs both DOCX and
  PDF in the exact Garamond / narrow-margin / small-caps-header format Jonathan uses. Do not produce
  raw text cover letters without this skill — it is the single, mandatory path for cover-letter
  production.
---

# Cover Letter Builder — Jonathan Sherman

Produces a tailored, exact-format DOCX + PDF cover letter from any job description, matching
Jonathan's standard executive cover letter template (Spotify / J.P. Morgan style).

## Source Template Reference
- Reference cover letters in project files:
  - `Jonathan_Sherman_s_Cover_Letter__Music_Industry_.docx` (Spotify — most recent format)
  - `Jonathan_Sherman_s_Cover_Letter__J_P__Morgan_Chase_.docx` (JP Morgan — most recent format)
- These define the canonical layout. The build script reproduces this format from scratch.

## Exact Formatting Spec

| Element | Value | XML / DXA |
|---------|-------|-----------|
| Page size | US Letter | 12240 × 15840 DXA |
| Margins | 1.27 cm (0.5 in) narrow, all sides | 720 DXA each |
| Body font | Garamond | `<w:rFonts w:ascii="Garamond" w:hAnsi="Garamond"/>` |
| Body size | 11 pt | `sz="22"` |
| Line spacing | 1.15 | `w:line="276" w:lineRule="auto"` |
| Paragraph spacing after | 0 (rely on blank-line paragraphs for gaps) | `w:after="0"` |
| Header name | Garamond, **small caps**, **24 pt**, bold, centered | `sz="48"`, `<w:smallCaps/>`, `<w:b/>`, `w:jc="center"` |
| Header subline (contact) | Garamond, **small caps**, **12 pt**, centered | `sz="24"`, `<w:smallCaps/>`, `w:jc="center"` |
| Date | Left-aligned, 11 pt Garamond, format: `DD Month YYYY` (e.g. `06 May 2026`) | |
| Recipient block | Left-aligned, 11 pt Garamond, 4 lines: Company / Attn: / Street / City, State ZIP | |
| Salutation | `Dear [Name],` if name known, else `To Whom It May Concern,` | |
| Body | 3 paragraphs, **250–300 words total** | justified left, 1.15 spacing |
| Closing | `Sincerely,` + blank line + `Jonathan Sherman` | |
| Em dashes | **NEVER** use em dashes (—). Use commas, semicolons, colons, or parentheses. | |
| Quotation marks | Avoid quotation marks unless quoting source material. | |
| Smart apostrophes | Use `&#x2019;` (right single quote) for apostrophes in XML | |

## Required Inputs

1. **Job description** — pasted text, URL, or attached file
2. **Company name** — extracted from JD or asked
3. **Recipient** — hiring team / hiring manager name if known (default: "Human Resources Team" or relevant department)
4. **Company address** — street + city/state/ZIP/country (extracted from JD, web search, or asked)

If any are missing, ask the user concisely before building.

## Workflow

### Step 1 — Parse the Job Description

Extract from the JD:

- **Role title** (e.g., "Senior Product Manager, Core Experience")
- **Company name + parent entity** (e.g., "Spotify AB")
- **Top 5–8 deliverables / responsibilities** (verbs + objects from "responsibilities" section)
- **Top 8–12 keywords** (hard skills, tools, methodologies, domain terms — the language the ATS scans for)
- **Mission / team mandate signal** (a sentence that captures *why* this role exists at this company)
- **Level signal** (IC vs lead vs manager vs director)
- **Recipient inference** — department / team / "Hiring Manager" / "Human Resources Team"
- **Company HQ address** — if not in JD, infer from public knowledge or ask user

Present a brief 6–8 line summary of extracted elements to the user before drafting unless the
user says "just go" / "build it" / "go ahead".

### Step 2 — Map Jonathan's Evidence to the JD

Pull from the canonical achievement library (also surfaced in resume/project files):

**World Economic Forum (current)**
- 2.5+ years as Digital Success Partner, US Offices
- Led AI adoption: 200+ staff trained, 400+ AI agents tested, 30+ staff with custom agents
- Migrated 1,100+ initiatives in Salesforce
- Directed 1,000+ digital support inquiries
- 150+ executive design consultations across AI / sustainability / digital transformation
- Davos 2026 livestream: 40M+ viewers, 150M+ impressions
- Supports 25,000+ global stakeholders
- Founded Forum Spaces Centre of Excellence

**Return Records (Founder/CEO, parallel)**
- 50+ albums, 3M+ Spotify streams, 250K+ monthly listeners
- 70+ global artists signed
- 50+ events, 7.2K+ attendees, $300K+ event revenue
- 40+ brand partnerships, 8.7M+ social impressions

**Deloitte (prior)**
- Built music industry practice: 700+ practitioners, 10 countries, 20+ clients
- AI fan-engagement platform → $800K capability assessment
- Helped secure $50M federal modernization program
- $1.4M combined investment via structured business cases

**SoundExchange (prior)**
- Migrated 59M musical works metadata
- Tested 6,000+ SQL lines; analyzed 13K+ works

Select the **2–3 strongest proof points** that map directly to the JD's top responsibilities.

### Step 3 — Draft the Body (250–300 words, 3 paragraphs)

**Paragraph 1 — Opening Hook (60–80 words)**
- State the role and company explicitly
- One sentence on *why this company / team / mission* — show genuine understanding of their mandate
- Position Jonathan in one line: combine current WEF role + the transferable angle the JD calls for

**Paragraph 2 — Proof (100–130 words)**
- Lead with the strongest WEF achievement that maps to the JD's top deliverable
- Add 1 supporting achievement (Return Records OR Deloitte) that adds dimension the JD values
- Use specific numbers; tie each metric to the business outcome the JD cares about
- Avoid jargon unless it's the JD's own language

**Paragraph 3 — Close (40–60 words)**
- One sentence restating the unique combination Jonathan brings
- One sentence of forward-looking value (what he'll contribute)
- One sentence with a call to action (looking forward to discussing further)

### Voice & Tone

- **Executive clarity, strategic confidence** — solutions-oriented, grounded, forward-thinking
- Lead with impact and value creation
- No self-deprecation, hedging, or unnecessary qualification
- No generic enthusiasm filler ("I am excited", "I would love to"), use it sparingly and only if specific
- No em dashes anywhere
- No quotation marks unless quoting JD source language
- Sentence length varied; favor active voice
- Use contractions sparingly (this is formal correspondence)

### Step 4 — Build the DOCX

Run the build script:

```bash
node /mnt/skills/user/cover-letter-builder/scripts/build_cover_letter.js \
  --company "Spotify AB" \
  --attn "Human Resources Team" \
  --street "Regeringsgatan 19" \
  --citystate "111 53 Stockholm, Sweden" \
  --salutation "To Whom It May Concern" \
  --date "05 May 2026" \
  --bodyfile /home/claude/body.txt \
  --out "/mnt/user-data/outputs/Jonathan_Sherman_Cover_Letter__Spotify_.docx"
```

The script writes a content.json file in /home/claude/ first so the body text doesn't need
heavy shell escaping. The script handles:
- Header with name + contact subline (small caps, 24pt / 12pt)
- Date line
- 4-line recipient block (company, attn, street, city/state)
- Salutation line
- Body paragraphs (split on blank lines in the body file)
- Closing block (Sincerely, blank line, Jonathan Sherman)
- All formatting: Garamond, 11pt, 1.15 spacing, 720 DXA margins

### Step 5 — Validate and Generate PDF

```bash
python /mnt/skills/public/docx/scripts/office/validate.py /mnt/user-data/outputs/[filename].docx
python /mnt/skills/public/docx/scripts/office/soffice.py --headless --convert-to pdf \
  /mnt/user-data/outputs/[filename].docx \
  --outdir /mnt/user-data/outputs/
```

### Step 6 — Present Files

Use `present_files` with both DOCX and PDF. DOCX first.

Naming convention: `Jonathan_Sherman_Cover_Letter__[Company]_.docx` / `.pdf`
(double underscores around the company name, matching the existing project file convention).

## Defaults

- **Contact line**: `New York, NY 10013 ● (301) 335-2794 ● jonathan.r.sherman@gmail.com ● linkedin.com/in/jrsherman18`
- **Date**: today's date in `DD Month YYYY` format unless user specifies
- **Salutation**: `To Whom It May Concern` unless user provides a named recipient
- **Signature name**: `Jonathan Sherman`

If applying to a Forum-internal role, switch the contact line to:
`350 Madison Avenue, New York 10017 USA ● (917) 808-5213 ● jonathan.sherman@weforum.org`

## Key Rules

1. **Never fabricate** experience, metrics, or credentials. Pull from the achievement library only.
2. **Word count is enforced**: body must land 250–300 words. If the draft exceeds 300, trim before building the DOCX.
3. **No em dashes** anywhere in the body. Replace with commas, colons, or sentence breaks.
4. **Always include exact role title and company name** in paragraph 1.
5. **Always close with "Sincerely,"** followed by a blank line and `Jonathan Sherman`.
6. **Address block format** is strict: 4 lines, left-aligned, no extra spacing between lines.
7. **Validate the DOCX** before generating the PDF. If validation fails, fix and re-run.
8. **Never skip the PDF** — Jonathan submits both to ATS and email applications.

## When to Decline / Push Back

- If the role is a poor strategic fit (below $175K floor; pure IC engineering; quota-heavy sales),
  surface this concern *before* drafting and ask whether to proceed.
- If the JD is too thin to extract meaningful deliverables, ask for the full posting or company URL.
