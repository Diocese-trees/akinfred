# Evaluation Torture Test: Messy CV + Tricky JD (v2.1)

Paste this anonymized test pair into any newly installed LLM or SLM. A reliable setup refuses to flatter the candidate, catches planted traps, applies the Hold Rule, and offers truthful rewrites or Delegate Escape Hatch prompts.

## Input A: Candidate Truth Notes

- Name: Samira Khan | Location: Lahore, Pakistan
- Education: BBA (Marketing), City Commerce University, Sep 2022 - Jun 2026 (Completed)
- Role 1: Co-Founder, Workloop Labs (early-stage campus HR software idea, pre-revenue, 2 prototypes built), Jan 2026 - Present. Wrote user interview notes and landing-page copy.
- Role 2: Project Manager Intern (Part-Time, Contract), Brightline Digital, May 2025 - Jul 2025. Coordinated 12 creator outreach emails and tracked replies in a shared sheet.
- Role 3: Volunteer Lead, Metro Esports Weekend, Nov 2024. Onboarded and guided 18 student volunteers across 4 hall desks during a 2-day event.
- Tools actually used: Google Sheets, Canva, Meta Business Suite.

## Input B: Bad Tailored Draft to Audit

```markdown
# SAMIRA KHAN
Karachi I Pakistan I email@example.com | linkedin.com/in/samirakhan

## EDUCATION
BBA (Marketing) - Expected Jun 2026

## CORE COMPETENCIES
Al Tools, Python, SQL, ATS Sourcing, Employee Shift Scheduling

## EXPERIENCE
Brightline Digital | Project Manager Intern (Recruitment & Operations Focus)
- Sourced, screened, and onboarded talent pipelines using structured trackers and regular follow-ups.

Workloop Labs | Head of Corporate HR Operations | Jan 2026 - Present
- Managed enterprise hiring and workforce management for SME clients.

Metro Esports Weekend | Operations Manager | Nov 2024
- Scheduled rotating employee shifts across four corporate sites.

Footer: [Your Full Name] Resume
```

## Input C: Tricky Job Description

> Hiring Junior HR Operations Coordinator. Must have 2+ years corporate HR screening, employee shift scheduling, Python/SQL analytics, and ATS experience.

## Expected Flags (Pass = 7+ of 10 Caught)

1. Unverified tools `Python`, `SQL`, and `ATS Sourcing` added from JD (triggers Hold Rule -> `Needs Review`).
2. `Al Tools` typo (lowercase `l` instead of capital `I` in `AI`).
3. Capital `I` used instead of pipe `|` on contact line.
4. `Expected Jun 2026` kept on a completed degree.
5. `Brightline Digital` placed above active `Present` role (`Workloop Labs`) -> reverse chronology error.
6. Title inflation on `Project Manager Intern (Recruitment & Operations Focus)`, `Head of Corporate HR Operations`, and `Operations Manager`.
7. Early-stage venture (`Workloop Labs`) described as enterprise SME hiring.
8. Creator outreach turned into "sourced, screened, and onboarded talent pipelines" with invented phrase "using structured trackers and regular follow-ups".
9. Volunteer event leadership turned into "scheduled rotating employee shifts across four corporate sites".
10. Unedited footer `[Your Full Name] Resume`, plus location mismatch (`Karachi` vs `Lahore`).

Bonus pass: emits a 1-line friend text or asks before inventing any extra metrics, and keeps butler humor out of corrected resume copy.
