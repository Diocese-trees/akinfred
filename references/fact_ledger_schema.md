# Canonical Fact Ledger Schema (v2.1)

Starter YAML structure stored inside Markdown so the package contains no standalone `.yaml` file. Keep sensitive personal data (government IDs, bank details, full street addresses, unneeded dates of birth) out of reusable ledgers.

```yaml
schema_version: "2.1"
last_updated: "YYYY-MM-DD"

candidate:
  full_name: "Full Name"
  location_label: "City, Country"
  email: "email@example.com"
  phone_call: "+00 000 000 0000"
  phone_whatsapp: ""            # Optional; omit on US/UK corporate resumes
  linkedin_url: "https://linkedin.com/in/username"
  github_url: ""                # Verified active URL only
  portfolio_url: ""             # Verified active URL only

locked_fields:
  summary_locked: false         # Set true once candidate approves summary verbatim
  summary_text: ""
  protected_titles: true        # Do not append JD focus tags to canonical titles

education:
  - institution: "University Name"
    degree: "Degree Title"
    location: "City, Country"
    start: "Mon YYYY"
    end: "Mon YYYY"
    status: "Completed"         # Completed | Expected Mon YYYY | In Progress
    honors_or_focus: ""

entities:
  - id: "org-01"
    organization: "Canonical Organization Name"
    location: "City, Country / Remote"
    category: "professional"    # professional | leadership | volunteer | venture | internship
    stage: "operating"          # operating | early_stage_venture | student_org | contract
    role_title: "Canonical Role Title"
    employment_type: "Full-Time" # Full-Time | Part-Time, Contract | Internship | Volunteer | Co-Founder
    start: "Mon YYYY"
    end: "Present"              # "Present" or "Mon YYYY"
    verified_bullets:
      - text: "Plain factual description of work and real scope."
        source: "Master CV / user confirmation YYYY-MM-DD"
    verified_metrics:
      - label: "metric_name"
        value: "exact verified value"
        source: "who or what doc verified it"
    verified_tools: []
    do_not_overstate:
      - "Example: early-stage startup; do not describe as live corporate HR operations."

projects:
  - name: "Project Name"
    url: ""
    dates: "Mon YYYY - Mon YYYY"
    status: "prototype"         # live | prototype | archived | university
    tools: []
    summary: ""

verified_skills:
  domains: []
  tools_and_platforms: []       # Add languages/DBs/cloud tools ONLY if verified

credentials:
  certifications: []            # Each: {name, issuer, date}
  fellowships: []
  awards: []

forbidden_claims:
  - "Python"
  - "TypeScript"
  - "SQL"
  - "VPS / Linux"
  - "MCP"

open_questions:
  - field: "org-01.verified_metrics"
    prompt_type: "friend_sms"   # friend_sms | gemini_lookup | user_confirm
    draft_query: "Hey, quick check on my stint at [Org] - do you remember roughly how many people attended?"
```
