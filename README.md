# radio-configs

Curated, CHIRP-compatible radio channel plans for common U.S. services, plus NOAA Weather Radio reference guides for the
Upper Midwest.

> [!NOTE]
> This is a data-first repository. There is no application runtime, package manager, or build pipeline.

> [!WARNING]
> Always verify frequencies, power limits, permitted uses, and local regulations for your radio model and jurisdiction
> before transmitting.

## Overview

This repository is built for people who want ready-to-review radio reference data without reverse-engineering a CHIRP
export from scratch.

It currently includes:

- **4 CHIRP stock CSVs** covering **149 total channels**
- **NOAA Weather Radio guides** for **5 Upper Midwest states**
- **Baofeng image files** for device-specific starting points and backups

## What you'll find here

| Area                   | Contents                                                 | Why it is useful                                                  |
|------------------------|----------------------------------------------------------|-------------------------------------------------------------------|
| `chirp-stock-configs/` | Header-first CSV channel plans in CHIRP import format    | Fast import into CHIRP or easy copy/paste into an existing image  |
| `noaa-locations/`      | NOAA Weather Radio reference guides and a regional index | Helpful when deciding which WX channels to prioritize by location |
| `radio-images/`        | Saved radio image files                                  | Device-specific snapshots and backups                             |

## Channel plan catalog

All CSV files under `chirp-stock-configs/` share the same **21-column CHIRP schema** and are intended to stay in that
format unless an explicit schema migration is requested.

| File                                               | Channels | Coverage                                               |
|----------------------------------------------------|---------:|--------------------------------------------------------|
| `chirp-stock-configs/US FRS and GMRS Channels.csv` |       52 | U.S. FRS and GMRS simplex + repeater-style memory plan |
| `chirp-stock-configs/US MURS Channels.csv`         |        5 | U.S. MURS channels                                     |
| `chirp-stock-configs/US Marine VHF Channels.csv`   |       50 | U.S. marine VHF channel plan                           |
| `chirp-stock-configs/US Aviation Frequencies.csv`  |       42 | Common U.S. aviation and emergency frequencies         |

Representative fields include `Location`, `Name`, `Frequency`, `Duplex`, `Offset`, `Mode`, `TStep`, `Power`, and
`Comment`.

## NOAA Weather Radio references

The NOAA content is organized as a lightweight reference set rather than a programmed channel plan.

- Regional index: [`noaa-locations/Upper-Midwest.md`](noaa-locations/Upper-Midwest.md)
- State guides:
    - [`Minnesota`](noaa-locations/States/Minnesota.md)
    - [`Wisconsin`](noaa-locations/States/Wisconsin.md)
    - [`Iowa`](noaa-locations/States/Iowa.md)
    - [`North Dakota`](noaa-locations/States/North%20Dakota.md)
    - [`South Dakota`](noaa-locations/States/South%20Dakota.md)

Each state guide groups transmitters into a **3×3 regional grid** to make nearby coverage easier to compare.

> [!TIP]
> NOAA Weather Radio reception is often usable at roughly **40–60 miles** from a transmitter, but terrain, antenna
> height, and local interference matter a lot.

## Using the CSV files with CHIRP

1. Open the target CSV from `chirp-stock-configs/`.
2. Import it into CHIRP, or copy selected records into an existing radio image.
3. Adjust model-specific fields if your radio requires it.
4. If you add or remove rows, reindex `Location` so it stays contiguous from `0`.
5. Validate before committing.

## Editing and validation workflow

Keep edits small and row-focused:

- Preserve the header exactly as-is.
- Keep one logical record per line.
- Preserve existing value conventions such as `2.0W`, `12.50`, `NFM`, and `Tone->Tone`.
- Avoid formatting-only changes.

For operational details such as inspection commands, validation commands, and contributor workflow, use
[`AGENTS.md`](AGENTS.md). Validation guidance there is written specifically for this repository's CSV files,
including cases where quoted commas appear in comment fields.

## Radio image files

The `radio-images/` folder currently contains dated Baofeng image files and matching backup images. Treat them as
reference snapshots: useful for comparison and recovery, but always confirm compatibility with your exact radio before
writing an image back to a device.

## Repository layout

- `README.md` — human-focused project overview and dataset guide
- `AGENTS.md` — contributor and automation workflow guidance, including validation steps
- `chirp-stock-configs/` — CHIRP-compatible stock channel CSV files
- `noaa-locations/` — NOAA Weather Radio regional and state reference guides
- `radio-images/` — saved radio image files for supported devices

