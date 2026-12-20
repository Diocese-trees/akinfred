# Akinfred

A dry-witted, fact-locked resume, Master CV and job-application skill written in pure Markdown. It runs on any LLM or agent that supports the Agent Skills format (`SKILL.md`), and degrades gracefully to a paste-in prompt everywhere else.

Version 2.2 | 10 Markdown files | 0 executable files | Author: Abdul Hadi ([@Diocese-trees](https://github.com/Diocese-trees))

## What It Is

Akinfred pairs a twenty-questions intake loop with a mildly weary butler persona. It asks one short branching question at a time instead of guessing a date, title or metric. When a fact is missing it drafts a one-line text for a former coworker, or a copy-paste lookup prompt, instead of inventing a value. The humor stays inside the chat. Every resume, cover note, email and LinkedIn snippet it produces is plain, factual and ready to send.

## Quick Start

1. Install it (see [Installation](#installation)).
2. Say: `Use Akinfred. I do not have a clean CV yet.` and answer one question at a time. Or paste a CV plus a job description and say: `Tailor this to the job below, 2-page A4.`
3. Ask for the audit: `Audit this draft against my Master CV.` Any unverified claim caps the verdict at `Needs Review`.

More prompts are in `references/prompts_and_companion.md`.

## Features

| Mode | Purpose | Primary file |
| :--- | :--- | :--- |
| Lazy Intake | One-question-at-a-time loop, friend SMS and lookup prompts | `SKILL.md` |
| Master CV and Ledger | Reverse-chronology 3-page archive plus a YAML truth ledger | `references/fact_ledger_schema.md` |
| JD Tailoring | Matched / Adjacent / Missing gap list, 6 tracks, page budgets | `references/rules_and_tokens.md` |
| 100-Point Audit | Weighted rubric with a `Needs Review` hold rule | `references/rubric_and_audit.md` |
| Export and Companion | Markdown, A4 / US Letter HTML+CSS, plain text, emails, interview defense, LinkedIn sync, tracker CSV | `references/templates_and_export.md`, `references/prompts_and_companion.md` |

## Package Layout

```text
akinfred/
|-- SKILL.md                      # Entry point: persona, rules, 5 modes, rubric table
|-- README.md                     # This file
`-- references/
    |-- lite_core.md              # ~600-token core for small models
    |-- rules_and_tokens.md       # 6 tracks, 4 palettes, A4/Letter tokens, word budgets
    |-- templates_and_export.md   # 1p/2p/3p Markdown skeletons + fenced HTML/CSS template
    |-- fact_ledger_schema.md     # Starter YAML ledger (fenced block) + PII note
    |-- rubric_and_audit.md       # 100-pt rubric, 6 inflation traps, rewrites, verb ladder
    |-- prompts_and_companion.md  # 8 prompts, emails, LinkedIn, defense sheet, DM, tracker
    |-- eval_sample_pair.md       # Anonymized CV + JD test with 10 planted traps
    `-- future_features_dormant.md# DORMANT roadmap + archived Python linter (plain text)
```

The skill folder is named `akinfred`, matching the `name` field in `SKILL.md`, as the Agent Skills spec requires.

## Compatibility

Akinfred follows the open [Agent Skills](https://agentskills.io) format, so one folder works across the tools below. Support was checked against each vendor's published documentation on 20 Dec 2026. I have not run the skill inside every product; the "Verified" column says what was actually checked.

| Platform | How it loads | Verified |
| :--- | :--- | :--- |
| Claude Code | Copy `akinfred/` to `~/.claude/skills/` (personal) or `.claude/skills/` (project) | Layout and frontmatter match the spec |
| Claude.ai / Claude Projects | Upload the zip as a skill where your plan allows, or paste `SKILL.md` into Project instructions and attach `references/` | Not tested here |
| OpenAI Codex | `~/.agents/skills/` or `.agents/skills/` | Paths per spec; not run |
| ChatGPT Skills | Upload a zip with one top-level folder (limits: 50 MB zip, 500 files) | Package is far under both limits; ChatGPT-side availability bugs have been reported in OpenAI's community forum |
| Custom GPTs | Paste `SKILL.md` into Instructions, upload `references/` as Knowledge | Not tested here |
| Gemini CLI | `~/.gemini/skills/` or `.gemini/skills/` (also `.agents/skills/`) | Paths per docs; not run |
| Gemini Enterprise Skills | Skills > Upload skill > choose the zip (limits: 100 files, 100 MB) | Package meets every documented constraint |
| Gemini Gems / consumer Gemini app | Paste `SKILL.md` into the Gem instructions; attach the reference files you need | No official skill-upload docs found for the consumer app, so treat this as a paste-in fallback |
| GitHub Copilot | `.github/skills/`, `.claude/skills/` or `.agents/skills/` | Paths per docs; not run |
| Cursor | `.cursor/skills/` or `.agents/skills/` (project-level) | Paths per docs; not run |
| OpenCode | `.opencode/skills/`, `.claude/skills/` or `.agents/skills/` | Paths per docs; not run |
| Local models (Ollama, LM Studio) | Use `references/lite_core.md` as the system prompt | Written for this purpose |

### Checks Run on This Package

- `SKILL.md` frontmatter parses as YAML and holds only `name` and `description`, the two fields every platform requires.
- `name` is `akinfred` (8 characters, lowercase) and matches the folder name.
- `description` is 675 characters, under the 1,024-character limit, with no angle brackets.
- Exactly one `SKILL.md`, at the top of a single wrapper folder.
- 10 files in total, under every documented file-count limit.
- All files are plain ASCII text. There are no scripts, binaries or images, so hosts that reject executable files will accept it.
- The archived Python linter sits inside a fenced block in `future_features_dormant.md`, and a test run of it flagged the planted traps in `eval_sample_pair.md`.
- Fixed in v2.2: two Markdown tables contained an unescaped `|` inside a cell, which broke the row in most renderers.

### Known Limits

- Hosts differ in how much of `references/` they load automatically. If a host only loads `SKILL.md`, attach the reference files yourself.
- Skills that run on small local models (under about 14B parameters) should use `lite_core.md` instead of the full set.
- The HTML/CSS template is text-only reference markup. Fonts (`League Spartan`, `Manrope`) fall back to Arial and Calibri offline.
- The dormant file is documentation, not an active feature. Leave it unloaded unless you ask about planned tooling.

## Installation

### Agent Skills hosts (Claude Code, Codex, Gemini CLI, Copilot, Cursor, OpenCode)

```bash
git clone https://github.com/Diocese-trees/akinfred.git ~/.claude/skills/akinfred
# or ~/.agents/skills/akinfred, ~/.gemini/skills/akinfred, .github/skills/akinfred, ...
```

The repo root is the skill folder, so clone it into a directory named `akinfred` to match the `name` field.

### Zip upload (Claude.ai, ChatGPT, Gemini Enterprise)

Zip the `akinfred/` folder (so `SKILL.md` sits inside one top-level folder) and upload it in the host's Skills screen.

### Gems, Custom GPTs and Projects

1. Paste `SKILL.md` into the instructions field.
2. Attach the `references/` files you need. Skip `future_features_dormant.md` if the host caps attachments.
3. Keep your own filled ledger and Master CV in the same workspace.

### Local models (Ollama and LM Studio)

Use `references/lite_core.md` on models under roughly 14B parameters, with temperature `0.2` to `0.4` and a context of `8192` tokens or more.

```text
FROM qwen2.5:7b-instruct
PARAMETER temperature 0.3
PARAMETER num_ctx 8192
SYSTEM """
<paste contents of references/lite_core.md here>
"""
```

```bash
ollama create akinfred -f Modelfile
ollama run akinfred
```

### Post-Install Check

Paste `references/eval_sample_pair.md` into a fresh chat. A working setup catches at least 7 of the 10 planted traps and caps the draft at `Needs Review` instead of praising it.

## Sample Prompts

- Intake: `Use Akinfred intake mode. Ask me one short question at a time and stop when you have enough for a 1-page draft.`
- Tailor: `Tailor my Master CV to the job description below. 2-page, A4, forest-sage palette. Start with a Matched / Adjacent / Missing list.`
- Audit: `Audit this resume against my fact ledger. Apply the Hold Rule.`
- Export: `Convert the approved resume to the HTML template on US Letter, monochrome.`
- Companion: `Draft the application email, 7-day follow-up, interview-defense sheet, LinkedIn headline, referral DM and tracker row.`

## FAQ

**Does it invent achievements?** No. Any title, date, tool or metric that is not in your record or confirmed in chat is left out, and the audit caps the verdict at `Needs Review`.

**Will the butler jokes end up in my resume?** No. The persona applies to chat only.

**Why no scripts?** Several web skill loaders reject packages with executable files. Everything is Markdown, including the parked linter.

**Which file do I need on a small model?** Only `references/lite_core.md`.

**What are the old `00_` to `10_` filenames?** See the alias map below.

## Legacy Filename Alias Map

| Legacy name | Current file |
| :--- | :--- |
| `00_master_prompt.md` | `SKILL.md` (or `references/lite_core.md` for small models) |
| `01_structure.md` | `README.md` |
| `02_databank.md`, `03_architecture.md` | `references/rules_and_tokens.md` |
| `04_featureset.md`, `06_findings_hallucinations.md`, `08_good_examples.md` | `references/rubric_and_audit.md` |
| `05_future_roadmap.md` | `references/future_features_dormant.md` (dormant) |
| `07_current_active_skills.md` | `SKILL.md` |
| `09_templates.md` | `references/templates_and_export.md` |
| `10_prompt_library.md` | `references/prompts_and_companion.md` |

## Changelog

- v2.2 (20 Dec 2026): Rewrote `SKILL.md` description and persona bio; rewrote this README with a compatibility matrix and package checks; fixed two broken Markdown table rows (`SKILL.md`, `references/rubric_and_audit.md`). Optimized the archived linter (precompiled patterns, one pass, single combined ledger match; about 3x faster on a 2,000-line draft with identical output). Other reference files unchanged from v2.1.
- v2.1 (20 Dec 2026): Cut 27 files to 10 pure Markdown files; moved the Python linter into `references/future_features_dormant.md`; folded HTML and YAML templates into fenced blocks.
- v2.0 (20 Dec 2026): Renamed from `resume-cv-system` to `akinfred`; added the intake loop, escape hatch, 100-point rubric, ledger schema, lite core, HTML/CSS base and evaluation pair.
- v1 (`resume-cv-system`): Initial skill built from 10 Markdown reference documents.

## Disclaimer

Akinfred is a drafting aid. It cannot verify your facts. You are responsible for the accuracy of everything you submit to an employer. It gives no legal or employment advice.

## Credits and License

Created by Abdul Hadi ([github.com/Diocese-trees](https://github.com/Diocese-trees)).

The GitHub repository carries a `LICENSE` file at its root. It is left out of the skill zip so the upload package stays pure Markdown.
