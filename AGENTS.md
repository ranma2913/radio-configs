# AGENTS.md

## Project Overview

This repository stores stock radio channel configuration CSV files intended for CHIRP-compatible workflows.

Current data sets:

- `chirp-stock-configs/US FRS and GMRS Channels.csv`
- `chirp-stock-configs/US MURS Channels.csv`

Project characteristics:

- Data-only repository (no application runtime)
- Source format: CSV (comma-separated, header-first)
- Primary concern: channel data correctness and schema consistency

## Repository Layout

```text
.
├── AGENTS.md
├── chirp-stock-configs/
│   ├── US FRS and GMRS Channels.csv
│   └── US MURS Channels.csv
└── .github/
    ├── instructions/
    └── prompts/
```

## Setup Commands

No package manager or dependency installation is required.

Required tools for validation:

- `bash`
- `awk`
- `wc`
- `sort`
- `uniq`

Quick environment check:

```bash
command -v awk wc sort uniq >/dev/null && echo "tooling OK"
```

## Development Workflow

Because this is a data repository, development means editing CSV files safely and validating them.

1. Edit only the intended file(s) under `chirp-stock-configs/`.
2. Preserve the exact header and column order.
3. Run validation commands in the "Testing and Validation" section.
4. Review diffs for unintended whitespace, delimiter, or ordering changes.

Common workflow commands:

```bash
# List all tracked CSV files
rg --files "chirp-stock-configs/*.csv"

# Show the first few records of a file
head -n 10 "chirp-stock-configs/US FRS and GMRS Channels.csv"

# Compare current changes
git --no-pager diff -- "chirp-stock-configs/*.csv"
```

## Testing and Validation

There is no unit/integration test framework in this repository. Use deterministic CSV checks instead.

Run all checks:

```bash
set -euo pipefail

for f in chirp-stock-configs/*.csv; do
  echo "Checking: $f"

  # 1) File is non-empty
  test -s "$f"

  # 2) Header exists and has expected field count (22 columns)
  header_cols=$(awk -F',' 'NR==1{print NF}' "$f")
  test "$header_cols" -eq 22

  # 3) Every data row matches header column count
  awk -F',' 'NR==1{n=NF; next} NF!=n{print "Column mismatch at line " NR " in " FILENAME; exit 1}' "$f"

  # 4) Location column is sequential (0..N-1)
  awk -F',' 'NR==2{expected=0} NR>1{if ($1 != expected) {print "Non-sequential Location at line " NR " in " FILENAME; exit 1}; expected++}' "$f"

done

echo "All CSV checks passed"
```

Useful targeted checks:

```bash
# Detect duplicate Name values in a file
awk -F',' 'NR>1{print $2}' "chirp-stock-configs/US FRS and GMRS Channels.csv" | sort | uniq -d

# Verify Frequency looks numeric for all data rows
awk -F',' 'NR>1 && $3 !~ /^[0-9]+(\.[0-9]+)?$/ {print "Bad Frequency at line " NR}' "chirp-stock-configs/US FRS and GMRS Channels.csv"
```

## CSV Editing Rules

- Keep header exactly as-is unless a schema migration is explicitly requested.
- Keep comma delimiter and do not switch to tabs/semicolons.
- Keep one logical record per line.
- Preserve quoting style; do not add or remove quotes unless needed for valid CSV.
- Do not reorder rows unless task explicitly asks for sorting/reindexing.
- If rows are added/removed, reindex `Location` so it remains contiguous from `0`.
- Keep units/style consistent with existing values (for example `2.0W`, `12.50`, `NFM`, `Tone->Tone`).

## Code Style and Conventions

Repository conventions for data changes:

- Make minimal diffs; avoid broad formatting-only edits.
- Change only the records requested by the task.
- Preserve existing filename casing and spacing.
- Prefer reproducible command-line checks over manual spot checks.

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
2. Verify diff only contains intended row-level changes.
3. Confirm `Location` index remains contiguous in touched files.

## Troubleshooting

Common issues and fixes:

- `Column mismatch at line X`: a comma was added/removed; inspect that row for unescaped commas.
- Non-sequential `Location`: reindex first column from `0` to `N-1`.
- Unexpected large diff: likely line ending or formatting normalization; reset and reapply minimal edits.

## Monorepo / Nested AGENTS.md

This repository is not a monorepo. A single root `AGENTS.md` is currently sufficient.
If subprojects are added later, place a nested `AGENTS.md` in each subproject so nearest-file precedence applies.
