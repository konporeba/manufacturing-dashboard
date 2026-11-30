# Manufacturing Dashboard

A Power BI report for a fictional food-processing plant. It covers safety, quality, environment, production planning, three production areas (grinding, extrusion and packaging) and waste, using one week of sample data.

The report is saved as a [Power BI Project (PBIP)](https://learn.microsoft.com/power-bi/developer/projects/projects-overview), so the report layout and data model are plain text files. You can read them, compare them and review changes in Git.

![Review page: the week's safety, quality, environment, plan and production figures on one page](screenshots/review.png)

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

## Screenshots

Captured from Power BI Desktop with the sample data.

**Safety**: safety issues by day, the issue log and the risk level of each plant area

![Safety page](screenshots/safety.png)

**Quality**: quality issues, non-conformances by line and day, and the right-first-time trend

![Quality page](screenshots/quality.png)

**Process**: plan realisation, efficiency and breakdowns for each extruder line

![Process page](screenshots/process.png)

**Waste**: non-conformances by line and type, the waste index against target, and waste by line and cause

![Waste page](screenshots/waste.png)

## Repository layout

```
database/   Sample data as Excel workbooks (one per table)
design/     Page background designs (SVG) used in the report
screenshots/ Screenshots of the report used in this README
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

The first time you open the project, Power BI Desktop has no cached data, so visuals stay empty until you complete steps 4 and 5.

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

The report uses these community custom visuals, which are embedded in the project:

- [Play Axis](https://github.com/mprozil/PlayAxis)
- [PayPal KPI Donut Chart](https://github.com/bliu5379/PayPal-PowerBI-Custom-Visuals)

## License

The report, data model, sample data and designs are released under the [MIT License](LICENSE). Third-party custom visuals and icons stay under their own licences.
