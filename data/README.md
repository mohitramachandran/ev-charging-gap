# Data

Raw files are not committed (the charger register is about 58 MB). Download them and put them in `data/raw/`.

| File | Where to get it | Notes |
| --- | --- | --- |
| Public charging register (Ladesaeulenregister) | Bundesnetzagentur, "Ladeinfrastruktur" page | Dec 2026 extract used here |
| Cars by district, FZ1.2, 2021 to 2026 | KBA, "Fahrzeugzulassungen" statistics | One file per year, 1 January stock |
| District boundaries VG250 | BKG, "Verwaltungsgebiete 1:250 000" | Use the Kreise layer |

Clean outputs written by the notebook go to `data/clean/` (district results, national forecast, sensitivities).They are the author's calculations, based on the sources above, which should be credited.
