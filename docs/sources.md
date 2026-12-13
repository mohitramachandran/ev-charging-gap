# Data and sources log

Every input, where it came from, and what is hard-coded. The "Checked" column shows whether the terms have been confirmed.

## Data inputs

| Input | Publisher | Used for | Licence or terms | Checked |
| --- | --- | --- | --- | --- |
| Public charging register, Dec 2026 extract | Bundesnetzagentur | Installed power and commissioning date per charge point | Attribution required; confirm terms on the publisher's page | to do |
| Cars by district, FZ1.2, 1 Jan 2021 to 2026 | KBA | Electric cars and plug-in hybrids per district; growth by district | Attribution required; confirm terms on the publisher's page | to do |
| District boundaries VG250 | BKG | Placing chargers in districts; the map | BKG licence, attribution required | to do |
| EU regulation 2023/1804 (AFIR) | European Union | 1.3 kW per electric car, 0.8 kW per plug-in hybrid | Public law | n/a |

## Hard-coded numbers in the notebook (need a source each)

| Name | What it is | Source | Status |
| --- | --- | --- | --- |
| `hist_share` | Electric share of new cars, 2015 to 2026 | KBA new-registration statistics (FZ 8 / FZ 28 and annual press releases: https://www.kba.de/DE/Statistik/Fahrzeuge/Umwelt/umwelt_node.html). 2020 to 2025 matches published KBA shares (6.7, 13.6, 17.7, 18.4, 13.5, 19.1 %) | 2015 to 2019 and the 2026 value (28.2 %, part-year) still to be checked against the KBA table |
| `new_bev` | New electric cars per year, 2021 to 2025: 355,961 / 470,559 / 524,219 / 380,609 / 545,142 | KBA annual new-registration results (Jahresbilanz), December press releases | Matches published KBA figures (checked 13 Dec 2026 via press coverage and VDA); link the KBA release for each year |
| `new_phev` | New plug-in hybrids per year, 2022 to 2025 | KBA annual new-registration results | 2025 (311,398) matches KBA. 2023 and 2024 are rounded in the notebook (175,700 / 192,000 vs 175,724 / 191,905 published). 2022 still to be checked |
| `START` | Electric cars on 1 Jan 2026: 2,034,260 | KBA press release 09/2026, vehicle stock on 1 Jan 2026: https://www.kba.de/DE/Presse/Pressemitteilungen/Fahrzeugbestand/2026/pm09_fz_bestand_pm_komplett.html | Matches the published figure |
| `MARKET` | New-car market per year, 2026 to 2030 (2.99 / 3.05 / 3.00 / 3.00 / 3.05 million) | Own assumption, not a KBA figure. Recent actual: about 2.86 million new cars in 2025 (KBA) | State this as an assumption wherever the number is shown; tested as a sensitivity (2.6 million) |
| NLL 12.5 GW (2030 reference) | Public charging power needed in 2030 in the reference scenario of the National Control Centre for Charging Infrastructure (NLL) study "Ladeinfrastruktur nach 2030/2035", published 30 Nov 2026 | NLL press release of 30 Nov 2026 and trade press reports of it; link the study PDF | Matches the published figure. Shown on the website as a reference line and in the text, labelled as possibly counting power differently |

## Our own choices

- The AFIR benchmark is a national target. Applying it to each district is our choice.
- Building pace: power added in the last 12 months repeated for 4 years (BUILD_YEARS = 4).
- Car splits v1 and v2 for 2030 (see the methodology report).
- Company-car headquarters districts (Wolfsburg, Ingolstadt, Muenchen, Stuttgart, Boeblingen) are flagged, not ranked.

## Limits that affect the numbers

- Today's need uses cars from 1 January 2026 and chargers from December 2026. This understates today's need, because the car fleet grew during 2026.
- The benchmark (AFIR) is a national target. Applying it to each district is a modelling choice, so results are a screening signal, not a legal test.
- The model counts installed charger power only. It does not model queues, grid connections, site quality or home and workplace charging.
- About 68% of today's power is in devices of 150 kW or more. Without them 284 districts would already be short.
- Five districts with company-car headquarters (Wolfsburg, Ingolstadt, Muenchen, Stuttgart, Boeblingen) are flagged, not ranked, because company cars registered there inflate the car counts.
- The building pace repeats each district's last 12 months. It is an assumption, not a forecast of what operators will build.
