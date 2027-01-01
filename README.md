# Manufacturing Dashboard

A Power BI report for a fictional food-processing plant. It answers the questions of a daily production meeting in one place: are we on plan, is everyone safe, which line is losing product, and are we using too much energy? It uses one week of sample data.

The report is saved as a [Power BI Project (PBIP)](https://learn.microsoft.com/power-bi/developer/projects/projects-overview), so the report layout and data model are plain text files. You can read them, compare them and review changes in Git.

**[Open the live report](https://app.powerbi.com/view?r=eyJrIjoiZDY1MWQ1YTQtOGYzNy00YTNlLTgxNjYtMWY5OTdmYmViYTYyIiwidCI6Ijk0MjBhYzFmLTQwNjctNGUzYy05NTRmLTZjMGUyMWI5MmZjNSJ9)** in your browser. You don't need an account or Power BI Desktop.

![Review page: key figures for safety, quality, resource use, production plan, grinding, drying and cooling, packaging and waste](docs/screenshots/02-review.webp)

## Key findings

The sample week looks fine at plant level, but the detail shows where the problems are:

- Output reached 99% of plan (627 of 635 tonnes).
- Packaging line C made only 70% of its plan, while the other three lines reached 98% or more. It also had the most breakdowns in packaging: 10.9% against a 7% target.
- Extruder line 2 is the weakest of the three, with 87% of plan and 13.4% breakdowns against a 5% target.
- Right-first-time rate was 70.7%, because 184 tonnes were put on quality hold.
- Gas use was 33 Nm³ per tonne against a target of 30. Electricity and water were on target.
- Waste was 76.4 tonnes, or 0.8% of production, within the 1% target. Extruder line 1 wasted the most (14.7 tonnes), and half of that came from screw and die changes.

## Report pages

| Page | What it shows |
| --- | --- |
| Home | Landing page with navigation to every area |
| Review | One-page summary of the key figures: safety, quality, environment, absence, plan and every production area |
| Safety | Safety issues, how many are resolved, and the risk level of each area |
| Quality | Quality issues, non-conformances, quality holds and right-first-time rate |
| Environment | Environmental issues and electricity, gas and water use per tonne against targets |
| Plan | Daily output against plan, with day-on-day change |
| Grinding | Grinder output against plan, efficiency, utilisation, right-first-time rate and waste |
| Process | Extruder lines EXT1–EXT3: output against plan, efficiency, breakdowns and planned downtime |
| Packaging | Packaging lines PKG-A to PKG-D: output against plan, efficiency and breakdowns against targets |
| Waste | Waste by area, line and reason against target, plus non-conformances |
| Quality Tooltip | Hidden page that shows non-conformances by final decision when you hover over the matrix on the Quality page |

Targets are stored as DAX measures, and colours show the status: green is on target, orange is slightly off and pink needs attention.

### Home

![Home page: title, short introduction and a button that opens the dashboard](docs/screenshots/01-home.webp)

### Safety

The plant map shows the risk level of every area, next to the issues behind it.

![Safety page: issues per day, issue details and a plant map with the risk level of each area](docs/screenshots/03-safety.webp)

### Quality

The matrix shows which line had non-conformances on which day, so repeated problems stand out.

![Quality page: issues per day, issue details, a line by weekday matrix of non-conformances and the daily quality trend](docs/screenshots/04-quality.webp)

### Environment

![Environment page: environmental issues and daily electricity, water and gas use per tonne](docs/screenshots/05-environment.webp)

### Production

Each line is compared with its own plan, day by day.

| Plan | Grinding |
| :---: | :---: |
| ![Plan page: daily plan realisation, output and plan](docs/screenshots/06-plan.webp) | ![Grinding page: plan realisation, efficiency, utilisation and right-first-time rate](docs/screenshots/07-grinding.webp) |
| **Process** | **Packaging** |
| ![Process page: plan realisation, efficiency and breakdowns for three extruder lines](docs/screenshots/08-process.webp) | ![Packaging page: plan realisation, efficiency and breakdowns for packaging lines A to D](docs/screenshots/09-packaging.webp) |

### Waste

The full page also has a filter for the production area on the left.

![Waste page: non-conformances by line and type, daily waste index, waste by line and waste by cause](docs/screenshots/10-waste.webp)

## Data model

The model is in import mode. The daily tables share a `calendar` table, and the grinder, extruder, packaging, waste and non-conformance tables also share an `area` table. All relationships are one-to-many.

| Table | Contents |
| --- | --- |
| `production`, `grinder`, `extruder`, `packaging` | Daily output against plan, for the plant and for each production area |
| `waste`, `nonconformances`, `holds` | Lost, non-conforming and blocked product |
| `issues` | Safety, quality and environment issues with their status |
| `sustainability` | Daily electricity, natural gas and water use |
| `absence_daily_trend`, `absence_details`, `absence_dept_summary` | Absence by day, department, shift and type |
| `area_status`, `work_orders` | Risk level and open maintenance actions for each area |
| `calendar`, `area` | Shared dates and production areas |
| `_measures` | 117 DAX measures: results, targets, changes from the previous day and labels |

## Repository layout

```
database/   Sample data as Excel workbooks (one per table)
design/     Page background designs (SVG) used in the report
docs/       Screenshots of the report
report/     The Power BI Project
  Manufacturing Dashboard.pbip            ← open this in Power BI Desktop
  Manufacturing Dashboard.Report/         report pages, visuals and images
  Manufacturing Dashboard.SemanticModel/  tables, relationships and DAX measures (TMDL)
```

## Opening the report

1. Install [Power BI Desktop](https://www.microsoft.com/power-bi/desktop) (Windows only).
2. Clone or download this repository.
3. Open `report/Manufacturing Dashboard.pbip`.
4. Go to **Home → Transform data → Edit parameters** and set **DataFolder** to the full path of this repository's `database` folder, for example `C:\Projects\manufacturing-dashboard\database`. Don't add a trailing backslash.
5. Click **Refresh**.

The first time you open the project, Power BI Desktop has no cached data, so visuals stay empty until you complete steps 4 and 5. The area pictures on the Waste page are loaded from the internet.

## Data

All data is fictional and was created for this project. It covers 4–10 August 2025. Names, logins, products and events don't refer to real people or companies.

| File | Contents |
| --- | --- |
| `production.xlsx` | Daily output against plan |
| `grinder.xlsx`, `extruder.xlsx`, `packaging.xlsx` | Output, efficiency, breakdowns and utilisation by line |
| `waste.xlsx` | Waste in tonnes by area, line and reason |
| `issues.xlsx` | Safety, quality and environment issues |
| `nonconformances.xlsx` | Product non-conformances and decisions |
| `holds.xlsx` | Pallets put on quality hold |
| `absence_*.xlsx` | Absence by day, department, shift and type |
| `sustainability.xlsx` | Electricity, natural gas and water use |
| `area_status.xlsx`, `work_orders.xlsx` | Area risk status and open maintenance actions |

## Credits

- Custom visual: [PayPal KPI Donut Chart](https://github.com/bliu5379/PayPal-PowerBI-Custom-Visuals), which Power BI Desktop downloads from AppSource
- [Play Axis](https://github.com/mprozil/PlayAxis) is also registered in the project, but no page uses it at the moment

## License

The report, data model, sample data and designs are released under the [MIT License](LICENSE). Third-party custom visuals and icons stay under their own licences.
