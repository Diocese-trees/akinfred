# Architecture, Track Overrides and Design Tokens (v2.1)

Unified guide for section ordering, edge cases, palettes, A4/US Letter spacing, word budgets, and regional hiring norms.

## Section Order by Track

Every track shares these defaults: separate distinct organizations, put `Present` roles first inside every section, label employment types honestly (`Full-Time`, `Part-Time, Contract`, `Internship`, `Volunteer`, `Co-Founder`), keep 2 to 3 distinct bullets per role, preserve locked summaries verbatim, drop filler sections unless requested, and keep a single-column reading order.

### Track 1: 2-Page Standard ATS Resume (Default)
Target: 700 to 750 words, 6 to 9 roles.
1. Header Block (uppercase name, target role subtitle, single-line contact info with `|` separators and active `https://` links)
2. Professional Summary (3 to 4 lines in a tinted left-bordered panel)
3. Education (reverse chronology, clear `Completed` or `Expected Mon YYYY` status)
4. Core Competencies and Tool Stack (3 to 4 inline groups plus one tinted Tool Stack bar)
5. Professional Experience (`Present` roles first)
6. Leadership and Community Experience (separate entities, `Present` roles first)
7. Certifications, Fellowships and Honors (role-relevant only)

### Track 2: 1-Page Compact / Entry-Level Resume
Target: 320 to 400 words, 3 to 5 roles.
1. Header Block
2. Professional Summary (2 to 3 plain sentences)
3. Education (often leads for recent graduates)
4. Core Competencies and Tools (2 to 3 compact lines)
5. Experience and Campus/Volunteer Leadership (merged into one block if fewer than 3 paid roles)
6. Certifications and Short Courses (only directly relevant ones)

### Track 3: Career Pivot Override
When shifting fields (such as Marketing/Community toward Talent Acquisition, Operations, or Project Management), lift the most relevant experience section (`Leadership, Talent & Operations`) directly above unrelated contracts while keeping reverse chronology inside each section. Trim unrelated bullets to 1 or 2 lines.

### Track 4: Tech / Software Engineering
Target: 1 page (350 to 450 words) early-career, or 2 pages (650 to 750 words) experienced.
1. Header Block (GitHub, portfolio, or live demo links when verified)
2. Short Summary (2 lines, optional for junior roles)
3. Technical Skills (grouped: Languages, Web/App, Data, Infrastructure - verified tools only)
4. Experience (reverse chronology, technical scope and real impact)
5. Projects / Open Source Builds (above Education once graduated, with repo or live URLs)
6. Education (after Projects, or right below Skills for current students)
7. Certifications (cloud, security, or vendor credentials only)

### Track 5: Academic / Research CV
Multi-page allowed (no 2-page cap).
1. Header Block (affiliation, ORCID / Google Scholar if verified)
2. Education and Thesis/Dissertation Title
3. Research Interests (short plain list)
4. Publications and Preprints (reverse chronology, uniform citations)
5. Teaching, Lab, and Research Positions
6. Grants, Fellowships, and Honors
7. Conference Talks, Posters, and Service

### Track 6: Legacy Portal Plain-Text Preview
For older ATS paste boxes (Taleo, Workday, government forms): strip tinted boxes, badges, icons, and HTML; use uppercase ASCII headings (`EXPERIENCE`), `- ` bullets, and `|` metadata lines; verify no role header detaches from its dates.

## Gaps and Concurrent Roles

- Career gaps under 3 months need no note. Gaps of 6+ months can appear as one plain dated line if the candidate completed verified study, caregiving, freelancing, or volunteering, with zero invented fillers.
- Concurrent roles both marked `Present` sort by most recent start date first (tie-breaker: closest relevance to the JD).
- Short contracts at the same employer stack under one organization header with separate dated sub-roles only if they truly belonged to the same company.

## Color Palettes

| Palette ID | Name | Primary | Secondary | Panel / Tint BG | Body Text | Muted Text | Border | Typical Fit |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `deep-purple` | Deep Purple Editorial | `#43225E` | `#4F2B62` | `#F3F0F6` | `#1E1B24` | `#524B5C` | `#D7CEE0` | Brand, marketing, strategy, creative, AI |
| `pink-purple` | Pink & Royal Purple | `#5B2172` | `#A62C6B` (alt `#C23B7D`) | `#FCF2F7` (alt `#F6EFF9`) | `#231926` | `#5D4A60` | `#E6CCE0` | Education, healthcare, psychology, PR |
| `forest-sage` | Forest & Sage Green | `#1C4532` | `#4F7762` | `#EEF3F0` | `#18231E` | `#4B5D54` | `#CBD9D1` | Finance, operations, analytics, accounts |
| `monochrome` | Monochrome ATS | `#111827` | `#374151` | `#F3F4F6` | `#111827` | `#4B5563` | `#D1D5DB` | Legal, engineering, strict ATS, banking |

## Page Dimensions and Typography

| Setting | A4 (`data-page="a4"`) | US Letter (`data-page="letter"`) |
| :--- | :--- | :--- |
| Width x Height | `210mm x 297mm` | `8.5in x 11in` |
| Outer Margins | `12mm 14mm 12mm 14mm` | `0.5in 0.55in 0.5in 0.55in` |
| Content Width | `182mm` | `7.4in` |
| Footer Clearance | `8mm` minimum | `0.3in` minimum |

- Display font: `"League Spartan", "Arial Black", Arial, sans-serif` (offline fallback prints cleanly without web-font fetches).
- Body font: `"Manrope", Calibri, "Segoe UI", Arial, sans-serif`.
- Scale: candidate name `22pt` uppercase (`letter-spacing: 0.06em`, `line-height: 1.05`); role subtitle `10.2pt-10.5pt`; contact line `8.6pt-8.8pt`; section headings `9.6pt-9.8pt` uppercase with `1.5px` bottom rule; role headers `9.6pt-9.8pt`; body copy `9.3pt-10pt` (up to `10.5pt-11pt` on roomy layouts) with `1.38-1.5` line height. Trim wording rather than shrinking body copy under `8.5pt`.
- Summary accent bar: `3px-3.5px solid var(--primary)`.
- Print rules: `print-color-adjust: exact`, `break-after: page`, `page-break-after: always` between `.page` blocks.

## Word and Bullet Budgets

| Document Type | Target Words | Recommended Roles | Bullets per Role | Typical Overflow Threshold |
| :--- | :--- | :--- | :--- | :--- |
| 1-page compact | `320 - 400` | `3 - 5` | `2 - 3` | Over `~450` words risks Page 2 spillover |
| 2-page ATS resume | `700 - 750` | `6 - 9` | `2 - 3` | Over `~850` words on A4 risks Page 3 spillover |
| 3-page Master CV | `950 - 1,150` | All verified entities | `1 - 4` | Over `~1,250` words risks Page 4 spillover |

## Hygiene, Naming and Regional Notes

- Separators: uniform pipe characters (`|`); never capital letter `I`.
- Dates: `Mon YYYY - Mon YYYY` or `Mon YYYY - Present` with ASCII hyphen and 3-letter months (`Jan` through `Dec`).
- Hyperlinks: clickable `https://` URLs with short display labels (`linkedin.com/in/username`, `github.com/username`, `portfolio.example`).
- Export filename: `First_Last_TargetRole_YYYY.pdf` (no spaces or `(final_v3_NEW)` tags).
- Regional habits vary by market: WhatsApp phone labels are common in South Asia, MENA, and parts of Europe, while US/UK corporate portals typically drop them. A4 is standard across Pakistan, Europe, and the Commonwealth; US Letter is standard in the US and Canada. Photos, dates of birth, marital status, and national IDs are generally omitted unless a local posting asks for them.
