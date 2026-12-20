# Future Planned Features and Dormant Code Archive

STATUS: DORMANT - REFERENCE ONLY. DO NOT LOAD OR EXECUTE DURING NORMAL SKILL RUNS.

This file stores planned roadmap upgrades plus the exact Python linting script removed from active v2.0 (`scripts/lint_resume.py`). No executable files are bundled in `akinfred/` v2.1; everything here is parked as plain Markdown until a user chooses to extract and run tools locally outside Gemini Web.

## Planned Roadmap Upgrades (Phases 1 to 3)

### Phase 1: Data and Truth Layer
- External canonical JSON/YAML ledger validation (checking `entities`, `exact_dates`, `verified_metrics`, and `locked_fields` outside chat history).
- Automated truthfulness diff engine flagging any newly introduced job title, tool, or authority verb absent from the Master CV or ledger.

### Phase 2: Layout and Export Automation
- Headless browser page-height validator (Playwright or Puppeteer) to measure rendered A4 / US Letter HTML height and catch Page 3 spillover before printing.
- Multi-page pagination engine to flow overflowing blocks cleanly from Page 1 -> Page 2 -> Page 3 instead of relying on manual trims or `overflow: hidden`.
- One-click multi-format exports to ATS-safe `.docx`, plain-text `.txt` (for legacy portals), and hyperlinked `.pdf`.

### Phase 3: Workflow and Tracking
- Automated JD parser and gap table extracting hard skills, soft skills, certifications, and seniority terms from pasted job ads.
- PDF text-layer round-trip test using `pdftotext` or `pdfplumber` to verify linear reading order and clickable hyperlinks after PDF export.
- Dedicated application version tracker linking sent resume version, date, job code, email draft, and rubric score.

## Planned Enhancement Ideas for the Archived Linter
- Reversed-chronology detector comparing parsed `Mon YYYY - Present` entries against prior dated roles.
- Bullet-count checker flagging roles with more than 3 bullets or duplicate verb/phrase openings.
- Local `pdftotext` wrapper checking extracted PDF text order against the source Markdown draft.
- Optional `.docx` generator script using `python-docx` for portals that reject PDF uploads.

## Dormant Archived Script: `lint_resume.py` (From v2.0)

Removed from `scripts/lint_resume.py` in v2.1 so the skill package contains zero executable `.py` files. To use it manually on a local machine later: copy the block below into a local `lint_resume.py`, optionally save the YAML block from `references/fact_ledger_schema.md` as `fact_ledger.yaml`, and run:

```bash
python3 lint_resume.py path/to/resume.md --mode 2p --ledger path/to/fact_ledger.yaml
```

```python
#!/usr/bin/env python3
"""Offline linter for Akinfred resume drafts (standard library only).

Checks word/line budgets, common formatting typos (Al vs AI, capital I pipes,
em/en-dashes, leftover placeholders, Expected degree tags), and optional drift
against forbidden_claims / verified_tools inside a YAML or JSON fact ledger.
"""

from __future__ import annotations

import argparse
import json
import re
import sys
from pathlib import Path

BUDGETS = {
    "1p": (320, 400, 450),
    "2p": (700, 750, 850),
    "3p": (950, 1150, 1250),
}

_MON = r"(?:Jan|Feb|Mar|Apr|May|Jun|Jul|Aug|Sep|Oct|Nov|Dec)"
MONTH_RE = re.compile(rf"\b{_MON}\s+\d{{4}}\s*-\s*(?:Present|{_MON}\s+\d{{4}})\b")
WORD_RE = re.compile(r"\b[\w'-]+\b")
URL_RE = re.compile(r"https?://\S+")
NOISE_RE = re.compile(r"[#*_`>|]")
AL_RE = re.compile(r"\bAl\b")
PIPE_RE = re.compile(r"\S+\s+I\s+\S+@|\S+@\S+\s+I\s+|\b[A-Z][a-z]+\s+I\s+[A-Z][a-z]+\s+I\s+")
PLACEHOLDER_RE = re.compile(r"\[Your Full Name\]|\[Full Name\]|\[Role Title\]|\[Company Name\]|\[Insert ", re.I)
EXPECTED_RE = re.compile(rf"\(Expected\b|\bExpected\s+(?:{_MON}|\d{{4}})", re.I)
HTTP_RE = re.compile(r"http://", re.I)


def strip_markdown_noise(text: str) -> str:
    return NOISE_RE.sub(" ", URL_RE.sub(" ", text))


def parse_simple_yaml_lists(path: Path) -> dict[str, list[str]]:
    """Minimal parser for forbidden_claims and verified_tools without PyYAML."""
    raw = path.read_text(encoding="utf-8")
    if path.suffix.lower() == ".json":
        data = json.loads(raw)
        tools = list(data.get("verified_skills", {}).get("tools_and_platforms", []))
        for ent in data.get("entities", []):
            tools.extend(ent.get("verified_tools", []))
        return {
            "forbidden_claims": [str(x) for x in data.get("forbidden_claims", [])],
            "verified_tools": [str(x) for x in tools],
        }

    result: dict[str, list[str]] = {"forbidden_claims": [], "verified_tools": []}
    active_key: str | None = None
    for line in raw.splitlines():
        stripped = line.strip()
        if not stripped or stripped.startswith("#"):
            continue
        if stripped.startswith("forbidden_claims:"):
            active_key = "forbidden_claims"
            continue
        if stripped.startswith(("verified_tools:", "tools_and_platforms:")):
            active_key = "verified_tools"
            inline = stripped.split(":", 1)[1].strip()
            if inline.startswith("[") and inline.endswith("]"):
                items = [i.strip().strip("\"'") for i in inline[1:-1].split(",") if i.strip()]
                result[active_key].extend(items)
                active_key = None
            continue
        if active_key and stripped.startswith("- "):
            val = stripped[2:].split("#", 1)[0].strip().strip("\"'")
            if val:
                result[active_key].append(val)
        elif not line.startswith(" "):
            active_key = None
    return result


def lint_text(text: str, mode: str, ledger_path: Path | None = None) -> dict[str, object]:
    findings: list[dict[str, str]] = []
    lines = text.splitlines()
    word_count = len(WORD_RE.findall(strip_markdown_noise(text)))
    lo, hi, overflow = BUDGETS[mode]

    if word_count > overflow:
        findings.append({"severity": "HOLD", "check": "word_budget",
            "detail": f"{word_count} words exceeds {mode} overflow threshold (~{overflow}); likely page spillover."})
    elif word_count > hi:
        findings.append({"severity": "WARN", "check": "word_budget",
            "detail": f"{word_count} words sits above target range {lo}-{hi} for {mode}."})
    elif word_count < lo:
        findings.append({"severity": "INFO", "check": "word_budget",
            "detail": f"{word_count} words sits below typical {mode} range {lo}-{hi} (fine if concise and truthful)."})

    line_count = 0
    for idx, line in enumerate(lines, start=1):
        if not line.strip():
            continue
        line_count += 1
        if AL_RE.search(line):
            findings.append({"severity": "WARN", "check": "al_ai_typo",
                "detail": f"Line {idx}: found 'Al' (lowercase L). Confirm it is not meant to be 'AI'."})
        if " I " in line and PIPE_RE.search(line):
            findings.append({"severity": "WARN", "check": "pipe_separator",
                "detail": f"Line {idx}: suspicious capital 'I' acting as a separator; use '|'."})
        if "\u2014" in line or "\u2013" in line:
            findings.append({"severity": "INFO", "check": "unicode_dash",
                "detail": f"Line {idx}: em-dash or en-dash found; replace with ASCII '-' for consistency."})
        if "[" in line and PLACEHOLDER_RE.search(line):
            findings.append({"severity": "HOLD", "check": "placeholder_leftover",
                "detail": f"Line {idx}: unedited placeholder found -> {line.strip()[:80]}"})
        if "xpected" in line.lower() and EXPECTED_RE.search(line):
            findings.append({"severity": "INFO", "check": "expected_degree",
                "detail": f"Line {idx}: '(Expected ...)' tag found. Confirm degree is not already completed."})
        if HTTP_RE.search(line):
            findings.append({"severity": "WARN", "check": "insecure_link",
                "detail": f"Line {idx}: uses http:// instead of https://."})

    date_count = sum(1 for _ in MONTH_RE.finditer(text))
    if not date_count:
        findings.append({"severity": "WARN", "check": "date_format",
            "detail": "No 'Mon YYYY - Mon YYYY / Present' date ranges detected."})

    if ledger_path and ledger_path.exists():
        claims = [c for c in parse_simple_yaml_lists(ledger_path)["forbidden_claims"] if c]
        if claims:
            blocked = re.compile(
                r"(?<!\w)(?:" + "|".join(re.escape(c.lower()) for c in claims) + r")(?!\w)")
            hits = set(blocked.findall(text.lower()))
            for claim in claims:  # keep ledger order and original casing
                if claim.lower() in hits:
                    findings.append({"severity": "HOLD", "check": "forbidden_claim",
                        "detail": f"Blocked term '{claim}' from fact ledger appears in draft."})

    has_hold = any(f["severity"] == "HOLD" for f in findings)
    return {
        "mode": mode,
        "word_count": word_count,
        "line_count": line_count,
        "date_ranges_found": date_count,
        "status": "NEEDS_REVIEW" if has_hold else "PASS_WITH_NOTES" if findings else "CLEAN",
        "findings": findings,
    }


def main() -> int:
    parser = argparse.ArgumentParser(description="Offline Akinfred resume draft linter")
    parser.add_argument("draft", type=Path, help="Path to Markdown or plain-text resume draft")
    parser.add_argument("--mode", choices=["1p", "2p", "3p"], default="2p", help="Target page budget")
    parser.add_argument("--ledger", type=Path, default=None, help="Optional fact_ledger.yaml or .json")
    parser.add_argument("--json", action="store_true", help="Print JSON output")
    args = parser.parse_args()

    if not args.draft.exists():
        print(f"Error: draft not found: {args.draft}", file=sys.stderr)
        return 2

    report = lint_text(args.draft.read_text(encoding="utf-8"), args.mode, args.ledger)
    if args.json:
        print(json.dumps(report, indent=2))
    else:
        print(f"Status: {report['status']} | Mode: {report['mode']} | Words: {report['word_count']} | Lines: {report['line_count']} | Dates: {report['date_ranges_found']}")
        for item in report["findings"]:
            print(f"  [{item['severity']}] ({item['check']}) {item['detail']}")
        if not report["findings"]:
            print("  No mechanical issues found.")

    return 1 if report["status"] == "NEEDS_REVIEW" else 0


if __name__ == "__main__":
    raise SystemExit(main())
```
