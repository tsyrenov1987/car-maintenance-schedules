# Car Maintenance Schedules (Open Dataset)

A free, open dataset of **manufacturer-recommended maintenance schedules for popular car models** —
oil change, tire rotation, brake fluid, transmission/coolant/spark-plug intervals, timing belt vs chain,
and the major mileage-milestone services. Compiled from manufacturer service guides, source-cited and
confidence-flagged.

Covers **15 popular US models** (Toyota Camry/Corolla/RAV4, Honda Civic/CR-V/Accord, Ford F-150,
Chevrolet Silverado 1500, Nissan Altima, Jeep Wrangler, Subaru Outback, Hyundai Elantra, Mazda CX-5,
Tesla Model 3, VW Jetta) — more added over time.

## Files
- [`data/maintenance-schedules.json`](data/maintenance-schedules.json) — structured data (`models[]` + `universal[]`)
- [`data/maintenance-schedules.csv`](data/maintenance-schedules.csv) — flat table, one row per model

## Data dictionary (per model)
| field | meaning |
|---|---|
| `make`, `model`, `years` | brand, model, generation/year range described |
| `engine_note` | common engine + oil grade |
| `intervals.oil_change` … `timing_belt_or_chain` | recommended service intervals |
| `intervals.major_service_milestones` | what happens at 30k / 60k / 90k / 100k miles |
| `model_specific_note` | model-specific gotcha (e.g. Honda 1.5T oil dilution, VW 1.4 TSI timing belt) |
| `source`, `confidence` | primary source + `high`/`medium` confidence flag |

## Notes & disclaimer
Intervals vary by exact trim, engine and model year, and most real-world drivers should follow the
**"severe service"** schedule. This dataset is **general information, not a substitute for your vehicle's
owner's manual** — always confirm against it.

## Browse it online / track your own car
- 🔎 Human-friendly per-model pages & a free lookup tool: **https://servlog.app**
- 📱 Track your own car's service history (free, no account): **[Servlog on the App Store](https://apps.apple.com/app/id6780549101)**

## License
Released under **[CC BY 4.0](LICENSE)** — free to use, share and adapt **with attribution** to
[servlog.app](https://servlog.app).

*Contributions welcome — open an issue or PR to add a model or correct an interval (with a source).*
