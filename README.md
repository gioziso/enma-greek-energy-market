# ENMA: Greek Energy Market Database and Analysis

A personal project to collect, store and analyze public data from the Greek power and gas markets in one PostgreSQL database.

**Status:** active, under development. The code is kept in a private repository. This page describes what the project does and how the data is checked.

## What it does

- Downloads public market data from four Greek sources and loads it into one database.
- Keeps the data up to date with automated daily pipelines and freshness checks.
- Builds analysis tables on top of the raw data (day-ahead market, intraday schedules, unit-level behavior).
- Uses the data to study how prices are formed in the Greek day-ahead market.

## Data sources

| Source | What it is | Format | Status |
|---|---|---|---|
| HENEX | Energy exchange: day-ahead, intraday and gas markets | Excel | Complete: 39 tables |
| IPTO (ADMIE) | Transmission system operator: schedules, balancing, reserves, system operation | Excel | Complete: 68 report types, 100k+ files, data from 2013 |
| DESFA | Natural gas system operator: hourly and daily gas flows | Excel | Imported: hourly gas consumption per exit point |
| DAPEEP | Renewables operator | PDF | Not started |

Additional data used in the analysis:

- **EU ETS:** carbon price and verified emissions data.
- **Temperature:** weather data downloaded for the location of each power plant (Copernicus).

## How the pipeline works

```
Source files  ->  Transform (clean CSV)  ->  Import (PostgreSQL)  ->  Analysis tables
```

- **Download:** one downloader per source. IPTO covers all 68 report types through the ADMIE API.
- **Transform:** one Python script per report type turns raw Excel into clean CSV. Scripts skip files that are already processed, so they can be run again safely.
- **Import:** one importer per report type. Every imported file is recorded in a registry table with a status (completed, empty, failed, pending).
- **Freshness checks:** scripts compare files on disk, the registry and the latest date in each table, and flag anything that is behind.

## Analysis layer

On top of the raw tables there are materialized views:

- Day-ahead market per time slot (prices, load, renewables, batteries, border flows) and per day.
- Planned schedules from the balancing process (ISP2 and the latest published ISP), per slot and per day.
- Unit-level views: the day-ahead position of about 60 units, and the full planned schedule and reserves of about 76 units.

The views are refreshed in a fixed order after each import.

## Unit costs and gas data

- **Unit costs:** variable costs per power plant (fuel, carbon and variable O&M), calculated from public prices and plant data.
- **Gas consumption:** hourly gas consumption from the gas system operator (DESFA), matched to the power plants that use it.
- **Heat-rate curves:** efficiency curves for 12 gas plants, built from real operating data (gas use, plant output and temperature) instead of textbook values.

## How the data is checked

Every view is checked against the raw source data before it is used. Examples:

- **Daylight saving time bug.** HENEX and IPTO number the slots differently on the 23-hour day in March. A join on slot number silently matched some schedule slots to the wrong price. The slots are now numbered from the real timestamps, and the fix was checked on every March change since 2021. The row count did not change.
- **Resolution change.** On 2025-10-01 the day-ahead market moved from 60 to 15 minutes and the ISP from 30 to 15. Energy is always calculated as `quantity x duration / 60`, so results stay comparable across the change.
- **Wrong units.** Reserve columns were energy-like in name but are committed capacity. They were renamed and re-checked against an independent calculation.
- **Source gaps.** Missing or odd source data (empty files, a layout change, a header problem) is listed openly with its status instead of being hidden.

## Example finding: which unit sets the price

In the day-ahead market, the last unit that is dispatched is often scheduled in a fractional amount of MW. This is used to find the price-setting unit in each slot.

- Out of about 68,000 slots, a price-setting unit or border was found in about 90%.
- About 4% are slots with very low prices, where renewables are probably setting the price.
- About 6% are slots where block orders hide the price-setting unit.
- Gas is the price-setting technology in most slots.

## Next steps

- Add ENTSO-E data for Greece and its neighbors.
- Mark-ups per unit (how far each plant's bid is above its cost), using the unit costs above.
- Ramp-rate curves for gas plants.
- More analysis, and clear charts and a simple report so the results are easy to read.
- Add DAPEEP data on renewables.

## Tools

Python, PostgreSQL, SQL. Claude Code is used as an assistant, with approval before every change, a read-only database role, backups, and the checks described above.

## Contact

Georgios Zisopoulos, Athens, Greece
