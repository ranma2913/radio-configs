# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [0.1.0] - 2026-03-14

### Summary

Initial repository population — radio configs, NOAA data, Baofeng images & Copilot tooling.

Establishes the full working state of the `radio-configs` repository from a bare skeleton
(`.gitignore` + `LICENSE` only) to a complete, validated CHIRP-compatible data store with
AI-assisted developer tooling.

### Added

- **CHIRP stock frequency data** — four CSV channel plans for US radio services:
    - `chirp-stock-configs/US Aviation Frequencies.csv` (42 channels)
    - `chirp-stock-configs/US FRS and GMRS Channels.csv` (52 channels)
    - `chirp-stock-configs/US Marine VHF Channels.csv` (50 channels)
    - `chirp-stock-configs/US MURS Channels.csv` (5 channels)
- **NOAA Weather Radio transmitter data** for the Upper Midwest region:
    - Per-state Markdown reference files: Iowa, Minnesota, North Dakota, South Dakota, Wisconsin
    - Regional summary: `noaa-locations/Upper-Midwest.md`
- **Baofeng radio image backups and active images** under `radio-images/Baofeng/`:
    - `Baofeng_GT-3TP_BF-F8HP_20260314_Backup.img` & `Baofeng_GT-3TP_BF-F8HP_20260314.img`
    - `Baofeng_UV-17ProGPS_BF-14H_20260314_Backup.img` & `Baofeng_UV-17ProGPS_BF-14H_20260314.img`
- **GitHub Copilot configuration suite** under `.github/`:
    - `instructions/context-engineering.instructions.md`
    - `instructions/update-docs-on-code-change.instructions.md`
    - `instructions/ai-prompt-engineering-safety-best-practices.instructions.md`
    - `instructions/prompt.instructions.md`
    - `prompts/create-agentsmd.prompt.md`, `create-llms.prompt.md`, `create-readme.prompt.md`
    - `git-commit-instructions.md` — deterministic commit message ruleset
- **Project documentation**:
    - `README.md` — human-focused project overview and quick-start guide
    - `AGENTS.md` — repository guide covering workflow, validation, and PR guidelines for AI agents
    - `llms.txt` — LLM-readable project context
- **Developer environment configs**:
    - `.github/CODEOWNERS`
    - `.idea/` IntelliJ settings and `.vscode/` VS Code extension recommendations

---

## [0.0.0] - 2026-03-14

### Added

- `.gitignore` and `LICENSE` (GNU GPL v3) — bare repository skeleton.

---

[0.1.0]: https://github.com/ranma2913/radio-configs/compare/v0.0.0...v0.1.0

[0.0.0]: https://github.com/ranma2913/radio-configs/releases/tag/v0.0.0

