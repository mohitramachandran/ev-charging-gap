# Data and sources log

Every input, where it came from, and what is hard-coded. Update the "Checked" column when you verify an item.

## Data inputs

| Input | Publisher | Used for | Licence or terms | Checked |
| --- | --- | --- | --- | --- |
| Public charging register, Dec 2026 extract | Bundesnetzagentur | Installed power and commissioning date per charge point | Check current terms on the publisher's page and attribute | |
| Cars by district, FZ1.2, 1 Jan 2021 to 2026 | KBA | Electric cars and plug-in hybrids per district; growth by district | Check current terms and attribute | |
| District boundaries VG250 | BKG | Placing chargers in districts; the map | Check the BKG licence (attribution required) | |
| EU regulation 2023/1804 (AFIR) | European Union | 1.3 kW per electric car, 0.8 kW per plug-in hybrid | Public law | |

## Hard-coded numbers in the notebook (need a source each)

| Name | What it is | Source | Status |
| --- | --- | --- | --- |
| `hist_share` | Historic electric share of new cars, 2015 to 2026 | KBA new-registration statistics | Add the table and link |
| `new_bev`, `new_phev` | Yearly new electric and plug-in hybrid registrations | KBA | Add the table and link |
| `MARKET`, `START` | New-car market size and fleet start values | KBA | Add the table and link |
| NLL 12.5 GW | National charging need cited from a national study | Not verified | Do not quote until checked; the deck and report do not use it |

## Our own choices

- The AFIR benchmark is a national target. Applying it to each district is our choice.
- Building pace: power added in the last 12 months repeated for 4 years (BUILD_YEARS = 4).
- Car splits v1 and v2 for 2030 (see the methodology report).
- Company-car headquarters districts (Wolfsburg, Ingolstadt, Muenchen, Stuttgart, Boeblingen) are flagged, not ranked.

## Known issues

1. Today's need uses cars from 1 Jan 2026 and chargers from Dec 2026, which understates today's need.
2. Figure titles and `results.json` meta still say "central case"; the site and deck say "today's pace".
3. District names in the notebook's geojson come from KBA; the site uses VG250 names.
4. The site's `districts.json` is not yet produced by the notebook.
5. The charger-matching cell fails on a re-run because `ch` already has a `code` column; drop it first.
