# Germany's charging gap in 2030

**Live site:** https://mohitramachandran.github.io/ev-charging-gap/

Does Germany have enough public charging power for the electric cars it expects in 2030, and in which of its 399 districts does it fall short?

**Answer in one line.** Nationally there is enough (9.5 GW installed against a 9.0 GW need in 2030), but if chargers keep being added at the pace of the last 12 months, 42 of 399 districts still fall below the EU benchmark, 25 of them in Bavaria, Baden-Wuerttemberg and Hesse. Across the sensitivities the range is 27 to 83 districts.

## What is in this repository

| Folder | Content |
| --- | --- |
| `notebooks/` | The Colab notebook that builds every number |
| `data/` | How to get the raw data; small clean result files |
| `figures/` | Charts used in the deck and report |
| `model/` | Excel model with live formulas (change the assumptions, see the results move) |
| `reports/` | Executive summary, methodology report(PDF), slide deck (PPT) |
| `docs/` | The interactive district map (GitHub Pages) and the sources log |

## Method in four lines

1. Benchmark: 1.3 kW per electric car and 0.8 kW per plug-in hybrid (EU regulation 2023/1804), applied per district.
2. Cars in 2030: a national forecast, split to districts two ways (v1 keeps today's shares; v2 follows recent growth).
3. Chargers in 2030: today's power plus the last 12 months of additions, repeated for four years.
4. A district is short when charger power is below its need.

Details, checks and limits: `reports/` and `docs/sources.md`.

## Limits

This is a screening tool. The benchmark is a national target applied locally by choice. It counts installed power, not queues, grid connections or home charging. Five company-car headquarters districts are flagged and not ranked.

## Run it again

1. Download the raw files listed in `data/README.md` into `data/raw/`.
2. Open the notebook in Google Colab, run the cells in order.
3. Results are written to `data/clean/`.

## Use of AI tools

The question, assumptions and checks are the author's. Claude (Anthropic) was used to help write code, charts and documents. All numbers were reproduced from the notebook's result files.

## Data attribution

Charging register: Bundesnetzagentur. Car stock: Kraftfahrt-Bundesamt (KBA). District boundaries: BKG (VG250). Check each publisher's current terms before reuse.

## Licence

Code and documents: MIT (see `LICENSE`). Data keeps its publishers' terms.

Author: Mohit Ramachandran, Stuttgart.
