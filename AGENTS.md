# AGENTS.md

## Project Overview

This repository stores stock radio channel configuration data and related reference material intended for
CHIRP-compatible workflows.

Current data sets:

- `chirp-stock-configs/US Aviation Frequencies.csv`
- `chirp-stock-configs/US FRS and GMRS Channels.csv`
- `chirp-stock-configs/US Marine VHF Channels.csv`
- `chirp-stock-configs/US MURS Channels.csv`
- `noaa-locations/Upper-Midwest.md`
- `noaa-locations/States/*.md`
- `radio-images/Baofeng/*.img`

Project characteristics:

- Data-only repository (no application runtime)
- Primary editable source format: CSV (comma-separated, header-first)
- Additional documentation format: Markdown
- Primary concern: channel data correctness, schema consistency, and documentation accuracy

## Repository Layout

```text
.
├── AGENTS.md
├── README.md
├── chirp-stock-configs/
│   ├── US Aviation Frequencies.csv
│   ├── US FRS and GMRS Channels.csv
│   ├── US Marine VHF Channels.csv
│   └── US MURS Channels.csv
├── noaa-locations/
│   ├── Upper-Midwest.md
│   └── States/
├── radio-images/
│   └── Baofeng/
└── .github/
    ├── instructions/
    └── prompts/
```

## Setup Commands

No package manager or dependency installation is required.

Required tools for validation:

- `python3`
- `bash`
- `awk`
- `wc`
- `sort`
- `uniq`

Quick environment check:

```bash
command -v python3 awk wc sort uniq >/dev/null && echo "tooling OK"
```

## Development Workflow

Because this is a data repository, development means editing CSV files safely and validating them.

1. Edit only the intended file(s) under `chirp-stock-configs/`.
2. Preserve the exact header and column order for CSV files.
3. Update `README.md` or other relevant docs when repository content or workflow guidance changes.
4. Run validation commands in the "Testing and Validation" section.
5. Review diffs for unintended whitespace, delimiter, quoting, or ordering changes.

Common workflow commands:

```bash
# List all tracked CSV files
rg --files "chirp-stock-configs/*.csv"

# List NOAA reference guides
rg --files "noaa-locations/**/*.md"

# Show the first few records of a file
head -n 10 "chirp-stock-configs/US FRS and GMRS Channels.csv"

# Compare current changes
git --no-pager diff -- README.md AGENTS.md chirp-stock-configs/ noaa-locations/
```

## Testing and Validation

There is no unit/integration test framework in this repository. Use deterministic CSV checks instead.

Important validation note:

- Some CSV comment fields contain quoted commas.
- Because of that, plain `awk -F','` field counting is not reliable for schema validation.
- Use a CSV-aware parser for full-row validation.

Run all checks:

```bash
python3 - <<'PY'
import csv
from pathlib import Path

for path in sorted(Path('chirp-stock-configs').glob('*.csv')):
    print(f"Checking: {path}")

    if path.stat().st_size == 0:
        raise SystemExit(f"{path}: file is empty")

    with path.open(newline='') as f:
        rows = list(csv.reader(f))

    header_len = len(rows[0])
    if header_len != 21:
        raise SystemExit(f"{path}: expected 21 columns, found {header_len}")

    for line_no, row in enumerate(rows[1:], start=2):
        if len(row) != header_len:
            raise SystemExit(f"{path}: column mismatch at line {line_no}")
        if row[0] != str(line_no - 2):
            raise SystemExit(f"{path}: non-sequential Location at line {line_no}")

    print(f"OK {path} ({len(rows) - 1} channels)")

print("All CSV checks passed")
PY
```

Useful targeted checks:

```bash
# Detect duplicate Name values in a file
awk -F',' 'NR>1{print $2}' "chirp-stock-configs/US FRS and GMRS Channels.csv" | sort | uniq -d

# Verify Frequency looks numeric for all data rows
python3 - <<'PY'
import csv

with open('chirp-stock-configs/US FRS and GMRS Channels.csv', newline='') as f:
    for line_no, row in enumerate(csv.reader(f), start=1):
        if line_no == 1:
            continue
        try:
            float(row[2])
        except ValueError:
            print(f"Bad Frequency at line {line_no}")
PY
```

## CSV Editing Rules

- Keep header exactly as-is unless a schema migration is explicitly requested.
- Keep comma delimiter and do not switch to tabs/semicolons.
- Keep one logical record per line.
- Preserve quoting style; do not add or remove quotes unless needed for valid CSV.
- Do not reorder rows unless task explicitly asks for sorting/reindexing.
- If rows are added/removed, reindex `Location` so it remains contiguous from `0`.
- Keep units/style consistent with existing values (for example `2.0W`, `12.50`, `NFM`, `Tone->Tone`).
- Keep service names and comments human-readable and consistent with neighboring rows.

## Code Style and Conventions

Repository conventions for data changes:

- Make minimal diffs; avoid broad formatting-only edits.
- Change only the records requested by the task.
- Preserve existing filename casing and spacing.
- Prefer reproducible command-line checks over manual spot checks.
- Keep `README.md` human-focused and avoid placing operational command blocks there.

## Build and Deployment

No build pipeline or deployment process is currently defined.

If this repository later feeds an external publishing or device-programming pipeline, document those steps here with
exact commands and expected outputs.

## Security Considerations

- Do not commit credentials, API keys, or personal identifiers.
- Treat this repository as public data unless explicitly stated otherwise.
- Validate incoming CSV edits before commit to reduce risk of malformed channel plans.

## Pull Request Guidelines

Recommended PR format:

- Title: `[radio-configs] <short summary>`
- Body should include:
    - What files changed
    - Why the change is needed
    - Validation commands run and their result

Before opening a PR:

1. Run all checks from "Testing and Validation".
2. Verify docs still match the current repository contents.
3. Verify diff only contains intended row-level changes.
4. Confirm `Location` index remains contiguous in touched files.

## Troubleshooting

Common issues and fixes:

- `Column mismatch at line X`: inspect the row for malformed quoting, an added/removed comma, or a broken CSV export.
- Non-sequential `Location`: reindex first column from `0` to `N-1`.
- Incorrect column count from `awk -F','`: expected when a quoted comment contains commas; use the CSV-aware validation
  above.
- Unexpected large diff: likely line ending or formatting normalization; reset and reapply minimal edits.

## Monorepo / Nested AGENTS.md

This repository is not a monorepo. A single root `AGENTS.md` is currently sufficient.
If subprojects are added later, place a nested `AGENTS.md` in each subproject so nearest-file precedence applies.
