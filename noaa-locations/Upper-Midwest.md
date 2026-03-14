# NOAA Weather Radio – Upper Midwest

This document acts as the index for NOAA Weather Radio transmitter locations across the Upper Midwest.

Each state document contains transmitter information organized into a **9-block regional grid** for consistency across
the repository.

Typical reliable NOAA Weather Radio reception ranges **40–60 miles from the transmitter**, depending on terrain, antenna
height, and local interference.

---

# State Documents

| State        | File                                     |
|--------------|------------------------------------------|
| Minnesota    | [Minnesota](./States/Minnesota.md)       |
| Wisconsin    | [Wisconsin](./States/Wisconsin.md)       |
| Iowa         | [Iowa](./States/Iowa.md)                 |
| North Dakota | [North Dakota](./States/North.Dakota.md) |
| South Dakota | [South Dakota](./States/South.Dakota.md) |

---

# Regional Layout

Each state file organizes transmitters using the following 9-region grid.

| Row         | West         | Central       | East         |
|-------------|--------------|---------------|--------------|
| **North**   | North-West   | North-Central | North-East   |
| **Central** | Central-West | Central       | Central-East |
| **South**   | South-West   | South-Central | South-East   |

This layout helps group transmitters geographically and makes it easier to compare coverage areas across neighboring
states.

---

# Repository Structure

```text
noaa-locations/
├── Upper-Midwest.md
└── States/
    ├── Iowa.md
    ├── Minnesota.md
    ├── North.Dakota.md
    ├── South.Dakota.md
    └── Wisconsin.md
```

---

# Notes

- NOAA Weather Radio transmitters often **overlap coverage areas**, particularly near state borders.
- A single county may receive alerts from **multiple transmitters**.
- Coverage radius is typically **40–60 miles**, but terrain and antenna height can affect reception.
- Some transmitters serving a state may be **physically located in a neighboring state**.

For official station listings and updates, consult the **National Weather Service NOAA Weather Radio station database**.