# Capital Bikeshare | Demand Intelligence
## Portfolio data analytics project — urban mobility / transport operations

**Completion status:** Completed data acquisition, validation, transformation, star-schema export, interactive offline HTML dashboard and Power BI implementation package.  
**Historical measurement period:** 1 January 2011 – 31 December 2012  
**Location:** Capital Bikeshare network, Washington, DC, USA  
**Project date:** 21 December 2026  
**Live dashboard:** [Launch the interactive dashboard](https://mdehteshamaslam.github.io/capital-bikeshare-demand-powerbi/bikeshare-demand-dashboard.html) — no download needed.  
**Offline option:** Open `bikeshare-demand-dashboard.html` in a modern browser. No installation or network connection needed.

![Capital Bikeshare dashboard static reference](bikeshare-dashboard-preview.png)

[Open the standalone dashboard source](bikeshare-demand-dashboard.html) · [Download the complete reproducible project ZIP](capital-bikeshare-demand-powerbi.zip). For interactive use, download the HTML and open it locally in your browser. The PNG is a static reference, not a browser screenshot.

## 1. Business problem
A bike-sharing operator needs to identify when demand is concentrated, which user segments account for demand, and how recorded weather conditions are associated with the hourly rental profile. These questions support hypotheses about staffing, fleet availability, maintenance windows, and commuter versus leisure services. This is a historical portfolio analysis, not an operational forecast. The source describes network-wide aggregated demand, not station-level supply or unmet demand.

Key questions:
- How did observed network rentals change across the two historical years?
- Which hours are busiest on working versus non-working days?
- How does the composition of casual and registered rentals vary?
- How do average rentals per observed hour differ by recorded weather category?
- Do missing timestamps, outlier counts or weather samples limit interpretation?

## 2. Source, acquisition and reuse
The dataset was downloaded directly from the University of California, Irvine's Machine Learning Repository, on **21 December 2026 (IST)**:
- Catalogue: https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset
- Actual downloaded ZIP: https://archive.ics.uci.edu/static/public/275/bike+sharing+dataset.zip
- Stable dataset DOI: https://doi.org/10.24432/C5W894
- Attribution: Fanaee-T, H. (2013). *Bike Sharing* [Dataset]. UCI Machine Learning Repository. DOI 10.24432/C5W894.
- Associated research: Fanaee-T, H., & Gama, J. (2013). *Event labeling combining ensemble detectors and background knowledge*, Progress in Artificial Intelligence. https://doi.org/10.1007/s13748-013-0040-3
- Source archive SHA-256: `b70182d0d0508e9abbb79306ce5c0cec34869000f8220175ac83d11dbe845401`.
- License verified on the current UCI catalogue: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Reuse and adaptation are supported with attribution, license reference and indication of changes. The original author is credited here and in the dashboard. The original archive and extracted files are preserved in `data/raw/`; cleaned derivatives are in `data/clean/`. Do not imply endorsement by Capital Bikeshare or UCI. The source's original README requests citation of the associated research; that citation is included above. This is project-specific implementation, not an official report.
- Provenance in the archive: the author aggregated historical Capital Bikeshare system logs on hourly and daily scales and joined weather and seasonal data. This project uses that released aggregate dataset, not the underlying independent trip logs.

The downloaded archive contains:
- hour.csv: 17,379 observed hourly rows, 17 fields, 1,156,736 bytes.
- day.csv: 731 daily rows, 16 fields, 57,569 bytes.
- Readme.txt: original documentation (included).
The current catalogue lists 17,389 instances, but the actual hourly file and original archive documentation have **17,379**. All figures in this project are calculated from the downloaded file, not the metadata headline.
Data dictionary: `DATA_DICTIONARY.md`.

## 3. Data cleaning and validation
The reproducible Python pipeline is in `src/clean_data.py`. It reads the original files and writes new model-ready CSVs; original bytes are unchanged. The intent is to identify and document real issues, not create artificial cleaning problems.

| Step | Approach | Why |
|---|---|---|
| 1. Profile structural data | Check required headers/order, count rows/columns, null cells and duplicates, compute SHA-256 | Provenance and basic integrity |
| 2. Exact duplicates | Drop exact duplicates only; fail on duplicate business keys or repeated record IDs | Prevent accidental double counting without masking conflicts |
| 3. Convert types | Parse dates with explicit ISO format; coerce numeric fields safely; require integer codes/counts | Preserve semantics and enable BI modeling |
| 4. Validate ranges | Hour 0–23; date and category codes allowed; normalized measurements in [0,1]; nonnegative rental counts | Reject invalid records rather than hide them |
| 5. Validate date flags | Verify source year/month/weekday versus parsed date and working-day status versus weekend/holiday flags | Consistent date filtering |
| 6. Reconcile | Verify total = casual + registered for each record and sum all three counts by date against day.csv | Prevent totals from being misrepresented |
| 7. Investigate coverage | Compare actual recorded hour labels to contiguous 24-hour-per-day grid; list 165 unobserved labels | Unobserved records are not proven zero |
| 8. Investigate extremes | IQR rule flags 505 observed hours above 642.5 rentals; keep them because counts reconcile and dataset describes real demand | Removing peak demand would bias staffing decisions |
| 9. Weather caveats | 22 humidity zeros, 2,180 normalized wind zeros, 2 normalized apparent-temperature zeros retained; no evidence to impute; temperature normalization descriptions conflict between source documents | Avoid unsupported physical conversions or changing values |
| 10. Decode & model | Map date/weather labels, derive calendar fields and humidity percentage, make dimension tables, check unique keys and referential integrity | Readable, scalable star schema |

### Quality checks before and after
| Check | Raw / profiled | Clean / verified |
|---|---:|---:|
| Hourly records | 17,379 | 17,379 |
| Daily records used for reconciliation | 731 | 731 |
| Hourly null cells | 0 | 0 |
| Daily null cells | 0 | 0 |
| Exact duplicate rows (hourly) | 0 | 0 |
| Duplicate date-hour keys | 0 | 0 |
| Rental component mismatches | 0 | 0 |
| Mismatch days against daily totals | 0 | 0 |
| Nominal date-hour labels | 17,544 | 17,544 |
| Unobserved clock labels | 165 | 165 (not imputed) |
| High counts above IQR threshold | 505 | 505 retained |
| Total rentals | 3,292,679 | 3,292,679 |

The date/hour labels are naive local-clock labels; daylight-saving transitions and zero/unreported periods cannot be distinguished from the source. The 99.06% nominal label coverage is a diagnostic, not an operational completeness guarantee. All daily counts reconcile exactly, but this does not establish why specific hourly rows are absent. Use observed hours as the denominator for averages. Avoid imputing 165 zeroes or creating fictitious hours. Severe weather has only three observations in this dataset; avoid strong conclusions.

Current UCI catalogue's season mapping (winter, spring, summer, fall) matches the dates associated with codes 1–4. The bundled Readme.txt has a different mapping; original codes are preserved and the catalogue-based choice is documented. The dashboard does not use normalized temperature as Celsius, because the two source documentation versions disagree about its transformation. Weather fields are contextual not causal. Detailed machine-readable QA: `reports/quality_report.json`, `reports/unobserved_hours.csv`, `reports/annual_summary.csv`, `reports/weather_summary.csv`.

## 4. Data model
A star schema with 17,379 fact rows at observed date/hour grain and three dimensions:
- **FactRentals**: historical count and measurements; Date, Hour, WeatherID foreign keys.
- **DimDate** (731 rows): year, month, quarter, weekday, season, holiday and working-day flags.
- **DimHour** (24 rows): local hour and display label.
- **DimWeather** (4 rows): condition code and readable labels.

Each dimension has a one-to-many active single-direction relationship to FactRentals. The daily source is a QA reference only, not a second fact table; adding both counts would double count. `powerbi/model.md` includes import instructions, field types, relationships, exact chart mappings and acceptance checks. `powerbi/measures.dax` contains the DAX calculations; `powerbi/theme.json` contains report colors.

## 5. KPI definitions
| KPI | Definition | Full dataset |
|---|---|---:|
| Total rentals | Sum of Rentals | 3,292,679 |
| Recorded hours | Count of hourly fact records | 17,379 |
| Avg / recorded hour | Total rentals ÷ Recorded hours | 189.5 |
| Registered rentals | Sum of RegisteredRentals | 2,672,662 |
| Casual rentals | Sum of CasualRentals | 620,017 |
| Registered share | Registered rentals ÷ Total rentals | 81.2% |
| Peak single hour | Maximum one hourly fact's rentals | 977 |
| Year-over-year change | (2012 total − 2011 total) ÷ 2011 total | +64.9% |

Counts do not measure distinct people or bicycles. The original data has no fare, revenue, capacity, utilization or trip-level fields; no financial KPIs or utilization rates are invented.

## 6. Interactive dashboard design
The offline HTML dashboard uses a professional navy/teal/orange palette and embeds just the validated facts needed for visualization. It is responsive, makes no external chart library calls, and provides an explicit CSV export of the filtered records.
- Global dropdowns: Year, Season, Day type and Weather; all visualizations and cards recalculate on change.
- Four cards: total rentals, mean per recorded hour, registered share, maximum single hourly count.
- Monthly stacked bars: registered and casual counts; missing months show grey marks, not fake observations.
- Hourly lines: two profiles (working/non-working), using arithmetic mean of available hourly rows per hour/day type.
- Weekly heatmap: mean by weekday/hour; hover or focus cells to inspect numeric average and sample size.
- Weather bars: means per hour with the underlying record count. Categories with fewer than 30 rows are explicitly flagged as small samples (a heuristic, not a statistical confidence guarantee).
- Operational observations update from current filters; empty choices show a no-observations message. Reset clears all filters. Export downloads the currently filtered minimal date/hour/rider/weather data (the full reusable clean fact CSV separately includes the weather measurements).

## 7. Key findings and operational recommendations
These calculations are from the full two-year data unless stated otherwise:

| Finding | Evidence | Suggested action / limitation |
|---|---|---|
| Demand grew strongly | 1,243,103 rentals in 2011 vs 2,049,576 in 2012 (+64.88%). Recorded hours: 8,645 vs 8,734. | Investigate network expansion and adoption when planning resources; dataset does not identify causes of growth. |
| Registered users dominate observed transactions | 2,672,662 registered (81.17%) vs 620,017 casual (18.83%). | Prioritize reliable commuter-oriented services while maintaining leisure offerings. These are rentals, not unique users. |
| Working-day peaks occur around commuting hours | Highest mean working-day hour is 17:00 (525.3), followed by 18:00 (492.2), then 08:00 (477.0). Non-working-day peak is 13:00 (372.7). | Use those hours as hypotheses for maintenance and staffing windows; obtain station-level occupancy/fleet data before detailed allocation. |
| Weather categories are associated with different recorded demand | Clear/few clouds: 204.9/hour (11,413 hours); mist/cloudy: 175.2/hour (4,544); light rain/snow: 111.6/hour (1,419), 45.5% lower than clear. Severe category: 74.3/hour (3), very uncertain. | Consider weather in capacity planning; control for season/time/day type before attributing an effect. |
| Strongest historical monthly volume | September 2012: 218,573 rentals. Peak observed hour was 18:00 on 12 Sep 2012 (977). | Preserve extreme observations as meaningful peaks and compare with external event logs if available. |
| Coverage gaps exist | 165 unobserved naive clock labels; totals reconcile with published daily data. | Track coverage and denominator explicitly; never treat missing hours as verified zeroes. |

No claim of causation, statistical significance, future performance or station-specific supply is made. Demand could be constrained by bike availability; data contains no measure of unmet demand. Weather is observational and potentially confounded. Source time period is historical, so comparisons are not evidence of current travel behavior.

## 8. Reproduce the work
### Option A — View the dashboard immediately
1. Extract ZIP.
2. Double-click `bikeshare-demand-dashboard.html` in a modern browser (Chrome, Edge, Firefox).
3. Use slicers; press Reset to restore full data; Export filtered CSV to inspect the visible selection.

### Option B — Rebuild from source
From the extracted project directory, Python 3.10+:
```sh
python -m pip install -r requirements.txt
# Optional, only if you need to independently re-fetch the archived data:
python src/fetch_data.py
python src/clean_data.py
python src/build_dashboard.py
```
The included archive is already downloaded and checksum-verified. The optional download script refuses to overwrite with a changed upstream archive. The pipeline checks all records, writes model files, quality reports and the HTML. Optional: install matplotlib and run `python src/build_preview.py` to regenerate the static preview. Do not run Python with the -O flag, as validation assertions would be disabled.

### Option C — Build in Power BI Desktop
Import the four cleaned CSVs, configure data types and active one-to-many relationships exactly as described in `powerbi/model.md`, add `powerbi/measures.dax` measures and import `powerbi/theme.json`. Recreate the visuals using the provided field mappings and validate totals against the acceptance checks. Native Power BI Desktop was not available for this project, so no .pbix file is included, and DAX/report steps are supplied for recreation rather than claimed to be executed in Desktop.

## 9. Verification scope
The cleaning pipeline executed successfully against the exact original UCI archive. The generated dashboard JavaScript was executed using Node with a minimal DOM test double (`node src/test_dashboard_logic.mjs`), checking headline totals, filter updates, chart markup, empty state, reset and CSV export. Browser-based rendering/interaction testing was not possible because the local Chromium executable was unavailable and installation was blocked; `src/test_dashboard.py` is included for optional full browser regression testing if Playwright and Chromium are installed. The PNG is a separately generated static reference using Matplotlib and the actual cleaned data; it is not a screenshot of the HTML. Native Power BI was unavailable, so Power BI implementation guidance and DAX were not executed inside Desktop.

## 10. File structure
```
bike-share-demand/
  README.md                Project overview, provenance, cleaning, findings, instructions
  DATA_DICTIONARY.md        Original and transformed column definitions
  bikeshare-demand-dashboard.html
  bikeshare-dashboard-preview.png
  requirements.txt
  data/raw/                 Original archive, hourly/daily files, original Readme
  data/clean/               FactRentals, DimDate, DimHour, DimWeather CSVs
  src/                      Fetch, cleaning, template, build and regression test scripts
  powerbi/                  Model and visual mapping, DAX measures, theme
  reports/                  QA JSON and diagnostic/summary CSVs
```

## 11. Portfolio presentation
Suggested title: **Capital Bikeshare Demand Intelligence | Power BI Analytics Portfolio**. Explain the distinction between a cleaning decision and a validation check: this dataset required structural validation and semantic transformation, not arbitrary dropping or imputing. Discuss how the star schema enables efficient filter propagation, how aggregation denominators influence readings, and how weak sample sizes and historical data constrain recommendations. If presenting the HTML version, disclose that it is a portable interactive reference and that Power BI Desktop recreation is a separate implementation step.
