# Unified Markdown Templates and HTML/CSS Export Spec (v2.1)

Standardized Markdown skeletons with ASCII hyphens, uniform `Mon YYYY - Mon YYYY / Present` date labels, and a fenced single-file HTML/CSS print template for when the user asks for styled PDF-ready markup (no standalone `.html` file is bundled in this package).

## Template 1: 1-Page Compact / Entry-Level Resume

Target: `320 - 400` words | `3 - 5` roles | `2 - 3` bullets per role.

```markdown
# FULL NAME
**Target Role Title | Primary Specialty**
City, Country | Phone | Email | [linkedin.com/in/username](https://linkedin.com/in/username)

## PROFESSIONAL SUMMARY
I am a [Degree/Background] [graduate / final-year student] with hands-on experience in [Skill 1], [Skill 2], and [Skill 3]. I am targeting a [Junior Role] position where I can apply [Core Strength] and build practical experience on a team.

## EDUCATION
**[Degree Title]**
[Institution] | [City, Country] | [Mon YYYY - Mon YYYY / Completed / Expected Mon YYYY]

## CORE COMPETENCIES
- [Category 1]: Skill A, Skill B, Skill C
- [Category 2]: Skill D, Skill E, Skill F
- Tools: Tool 1, Tool 2, Tool 3

## EXPERIENCE
**[Organization Name]** | [City, Country]
**[Canonical Role Title (Internship / Part-Time, Contract / Volunteer)]** | [Mon YYYY - Mon YYYY / Present]
- [Action verb] + [task and scope/tool] + [verified outcome or standard upheld].
- [Action verb] + [task and scope/tool] + [verified outcome or standard upheld].

## CERTIFICATIONS & COURSES
- **[Course Name]** | [Provider] | [Mon YYYY / YYYY]
```

## Template 2: 2-Page ATS-Optimized Resume

Target: `700 - 750` words | `6 - 9` roles | `2 - 3` bullets per role. Include `WhatsApp`, `GitHub`, or `Portfolio` only when relevant to the role and region.

```markdown
# FULL NAME
**Target Role Title | Specialty 1 | Specialty 2**
City, Country | Phone | Email | [linkedin.com/in/username](https://linkedin.com/in/username) | [Portfolio/GitHub](https://example.com)

## PROFESSIONAL SUMMARY
[Sentence 1: role identity, verified years of experience, and main domain.]
[Sentence 2: strongest verified outcome or cross-team scope.]
[Sentence 3: clear alignment with the target role.]

## EDUCATION
**[Degree Title]**
[Institution] | [City, Country] | [Mon YYYY - Mon YYYY / Completed / Expected Mon YYYY]

## CORE COMPETENCIES
- [Competency Group 1]: Verified JD-aligned keywords
- [Competency Group 2]: Verified JD-aligned keywords
- [Competency Group 3]: Verified JD-aligned keywords
- Tool Stack: Tool 1, Tool 2, Tool 3, Tool 4

## PROFESSIONAL EXPERIENCE
**[Organization Name]** | [City, Country]
**[Canonical Role Title (Full-Time / Part-Time, Contract / Internship)]** | [Mon YYYY - Present / Mon YYYY]
- [Action verb] + [scope or tool] + [verified result].
- [Action verb] + [scope or tool] + [verified result].

## LEADERSHIP & COMMUNITY EXPERIENCE
**[Organization Name]** | [City, Country]
**[Canonical Role Title]** | [Mon YYYY - Present / Mon YYYY]
- [Action verb] + [team or community scope] + [verified outcome].
- [Action verb] + [team or community scope] + [verified outcome].

## CERTIFICATIONS, FELLOWSHIPS & HONORS
- **[Credential Name]** | [Issuer] | [Mon YYYY / YYYY]
```

## Template 3: 3-Page Master CV Archive (Standalone)

Target: `950 - 1,150` words | All verified entities | `1 - 4` bullets per role. Pair with a filled ledger from `references/fact_ledger_schema.md`.

```markdown
# FULL NAME
**Primary Domain | Secondary Specialty | Third Specialty**
City, Country | Phone (Call) | [Optional: Phone (WhatsApp)] | Email | [linkedin.com/in/username](https://linkedin.com/in/username) | [github.com/username](https://github.com/username) | [Portfolio](https://example.com)

## LOCKED PROFESSIONAL SUMMARY
[Verbatim approved summary. Leave untouched during tailoring unless explicitly requested.]

## EDUCATION
**[Degree Title]**
[Institution] | [City, Country] | [Mon YYYY - Mon YYYY / Completed / Expected Mon YYYY]
- Relevant focus / thesis (optional): [verified detail]

## VERIFIED COMPETENCIES & TOOL STACK
- [Domain 1]: Verified skills only
- [Domain 2]: Verified skills only
- [Domain 3]: Verified skills only
- Tools & Platforms: Tool 1, Tool 2, Tool 3

## PROFESSIONAL EXPERIENCE (SEPARATE ENTITIES, REVERSE CHRONOLOGY)
**[Organization Name]** | [City, Country / Remote]
**[Canonical Role Title (Full-Time / Part-Time, Contract / Internship / Co-Founder)]** | [Mon YYYY - Present / Mon YYYY]
- [Verified bullet with source metric or concrete standard]
- [Verified bullet]
- [Verified bullet]

## LEADERSHIP, CAMPUS & COMMUNITY ROLES
**[Organization Name]** | [City, Country]
**[Canonical Role Title (Volunteer / Core Team / Officer)]** | [Mon YYYY - Present / Mon YYYY]
- [Verified bullet]
- [Verified bullet]

## WEB PROJECTS & BUILDS
**[Project Name]** | [Live URL](https://example.com) | [Mon YYYY - Present / Mon YYYY]
- [One-line verified build summary + real tools used; mark early-stage or prototype status clearly.]

## CERTIFICATIONS, FELLOWSHIPS & WORKSHOPS
- **[Credential Name]** | [Issuer] | [Mon YYYY / YYYY]

## HONORS & AWARDS
- **[Award / Recognition]** | [Issuer / Event] | [Mon YYYY / YYYY]
```

## Print-Ready HTML/CSS Reference Template (Text-Only Reference)

When the user asks for an HTML file to print to PDF from a browser, adapt this static markup and CSS (no JavaScript). Swap `data-theme` (`deep-purple`, `pink-purple`, `forest-sage`, `monochrome`) and `data-page` (`a4` or `letter`; also update `@page { size: letter; }` for US Letter).

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>First_Last_TargetRole_2026</title>
  <style>
    :root {
      --primary: #43225E; --secondary: #4F2B62; --panel-bg: #F3F0F6;
      --text: #1E1B24; --muted: #524B5C; --border: #D7CEE0;
      --page-w: 210mm; --page-h: 297mm; --pad-y: 12mm; --pad-x: 14mm;
      --font-display: "League Spartan", "Arial Black", Arial, sans-serif;
      --font-body: "Manrope", Calibri, "Segoe UI", Arial, sans-serif;
    }
    body[data-theme="pink-purple"] {
      --primary: #5B2172; --secondary: #A62C6B; --panel-bg: #FCF2F7;
      --text: #231926; --muted: #5D4A60; --border: #E6CCE0;
    }
    body[data-theme="forest-sage"] {
      --primary: #1C4532; --secondary: #4F7762; --panel-bg: #EEF3F0;
      --text: #18231E; --muted: #4B5D54; --border: #CBD9D1;
    }
    body[data-theme="monochrome"] {
      --primary: #111827; --secondary: #374151; --panel-bg: #F3F4F6;
      --text: #111827; --muted: #4B5563; --border: #D1D5DB;
    }
    body[data-page="letter"] {
      --page-w: 8.5in; --page-h: 11in; --pad-y: 0.5in; --pad-x: 0.55in;
    }
    @page { size: A4; margin: 0; }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: var(--font-body); color: var(--text); background: #E5E7EB;
      line-height: 1.4; font-size: 9.4pt;
      -webkit-print-color-adjust: exact; print-color-adjust: exact;
    }
    .page {
      width: var(--page-w); min-height: var(--page-h); margin: 10px auto;
      padding: var(--pad-y) var(--pad-x); background: #FFFFFF;
      box-shadow: 0 2px 10px rgba(0,0,0,0.08);
      display: flex; flex-direction: column;
    }
    .header { border-bottom: 2px solid var(--primary); padding-bottom: 7pt; margin-bottom: 9pt; }
    .name { font-family: var(--font-display); font-size: 22pt; font-weight: 800; letter-spacing: 0.06em; text-transform: uppercase; color: var(--primary); line-height: 1.05; }
    .subtitle { font-size: 10.2pt; font-weight: 600; color: var(--secondary); margin-top: 2pt; letter-spacing: 0.02em; }
    .contact { font-size: 8.6pt; color: var(--muted); margin-top: 4pt; line-height: 1.35; }
    .contact a { color: var(--primary); text-decoration: none; }
    .summary-panel { background: var(--panel-bg); border-left: 3.5px solid var(--primary); padding: 7pt 10pt; margin-bottom: 10pt; font-size: 9.4pt; line-height: 1.44; }
    section { margin-bottom: 9pt; }
    h2 { font-family: var(--font-display); font-size: 9.6pt; font-weight: 700; text-transform: uppercase; letter-spacing: 0.09em; color: var(--primary); border-bottom: 1.5px solid var(--primary); padding-bottom: 2pt; margin-bottom: 5.5pt; }
    .skills-list { list-style: none; margin-bottom: 4pt; }
    .skills-list li { margin-bottom: 2pt; }
    .tool-bar { background: var(--panel-bg); border-left: 3px solid var(--secondary); padding: 4pt 8pt; font-size: 8.8pt; margin-top: 4pt; }
    .entry { margin-bottom: 7pt; break-inside: avoid; page-break-inside: avoid; }
    .entry-org { font-family: var(--font-display); font-size: 9.6pt; font-weight: 700; color: var(--text); }
    .entry-meta { color: var(--muted); font-weight: 400; font-size: 8.8pt; }
    .entry-role { font-weight: 700; color: var(--secondary); font-size: 9.2pt; }
    .entry-date { font-size: 8.7pt; color: var(--muted); margin-bottom: 2pt; }
    ul.bullets { padding-left: 14pt; margin-top: 2pt; }
    ul.bullets li { margin-bottom: 2pt; line-height: 1.39; }
    .footer { margin-top: auto; padding-top: 6pt; border-top: 1px solid var(--border); font-size: 7.8pt; color: var(--muted); display: flex; justify-content: space-between; }
    @media print {
      body { background: #FFFFFF; }
      .page { margin: 0; box-shadow: none; min-height: var(--page-h); }
      .page:not(:last-child) { break-after: page; page-break-after: always; }
    }
  </style>
</head>
<body data-theme="deep-purple" data-page="a4">
  <main class="page">
    <header class="header">
      <h1 class="name">FULL NAME</h1>
      <div class="subtitle">Target Role Title | Specialty 1 | Specialty 2</div>
      <div class="contact">City, Country | +00 000 000 0000 | email@example.com | <a href="https://linkedin.com/in/username">linkedin.com/in/username</a></div>
    </header>
    <div class="summary-panel">Plain 2 to 4 sentence summary anchored in verified experience and the target role.</div>
    <section>
      <h2>Education</h2>
      <div class="entry">
        <div class="entry-org">Degree Title <span class="entry-meta">| Institution, City, Country</span></div>
        <div class="entry-date">Mon YYYY - Mon YYYY (Completed)</div>
      </div>
    </section>
    <section>
      <h2>Core Competencies</h2>
      <ul class="skills-list">
        <li><strong>Competency Group 1:</strong> Verified JD-aligned skill, skill</li>
      </ul>
      <div class="tool-bar"><strong>Tool Stack:</strong> Verified Tool 1, Tool 2</div>
    </section>
    <section>
      <h2>Professional Experience</h2>
      <div class="entry">
        <div class="entry-org">Organization Name <span class="entry-meta">| City, Country</span></div>
        <div class="entry-role">Canonical Role Title (Employment Type)</div>
        <div class="entry-date">Mon YYYY - Present</div>
        <ul class="bullets">
          <li>Action verb + concrete scope or tool + verified result or standard upheld.</li>
        </ul>
      </div>
    </section>
    <footer class="footer"><span>Full Name - Resume</span><span>Page 1 of 1</span></footer>
  </main>
</body>
</html>
```

## Legacy Portal Plain-Text Rules

Convert `##` headings to uppercase plain lines (`EXPERIENCE`), remove bold/italic markers and HTML tags, use `- ` for bullets, and confirm reading order top to bottom so dates stay attached to their roles.
