# Data dictionary

## Original data (UCI)
Source grain: each row of hour.csv is an observed hourly aggregate (not individual bike trips). day.csv is a daily aggregate; it is used only for validation. The archive's source README is preserved verbatim in data/raw. Type conventions are derived from the original file and UCI catalogue.

| Original column | Type / values | Meaning |
|---|---|---|
| instant | integer ID | Source record index, unique separately in each file |
| dteday | YYYY-MM-DD | Date |
| season | categorical 1–4 | Current UCI catalogue: 1 winter, 2 spring, 3 summer, 4 fall. Source Readme.txt uses shifted labels; calendar dates support current catalogue mapping. |
| yr | 0/1 | 2011/2012 |
| mnth | 1–12 | Calendar month |
| hr | 0–23, hourly only | Local clock hour label (no timezone offset in source) |
| holiday | 0/1 | Not holiday / holiday |
| weekday | 0–6 | Sunday through Saturday |
| workingday | 0/1 | Non-working day / working day (not weekend or holiday) |
| weathersit | 1–4 | 1 clear/few clouds; 2 mist/cloudy; 3 light rain/snow and related light precipitation; 4 severe precipitation/mixed conditions. These simplified display labels summarize bundled definitions. |
| temp | normalized decimal 0–1 | Temperature. Source README and current catalogue give conflicting normalization descriptions, so retained as normalized, not converted to physical °C. |
| atemp | normalized decimal 0–1 | Apparent temperature; same unit caution as temp |
| hum | normalized decimal 0–1 | Relative humidity divided by 100; project converts back to percent |
| windspeed | normalized decimal 0–1 | Normalized wind speed; kept in source scale (physical unit not established unambiguously) |
| casual | nonnegative integer | Rentals by casual users |
| registered | nonnegative integer | Rentals by registered users |
| cnt | nonnegative integer | Total rentals, equal to casual + registered |

## Cleaned star schema
**FactRentals.csv**

| Column | Type | Transformation / definition |
|---|---|---|
| RecordID | whole number | instant, source lineage |
| Date | date | parsed dteday; FK to DimDate |
| Hour | whole number | hr; FK to DimHour |
| WeatherID | whole number | weathersit; FK to DimWeather |
| Rentals | whole number | cnt |
| CasualRentals | whole number | casual |
| RegisteredRentals | whole number | registered |
| TempNormalized | decimal | temp retained |
| FeelsLikeNormalized | decimal | atemp retained |
| HumidityPct | decimal | hum × 100, rounded to two decimal places |
| WindSpeedNormalized | decimal | windspeed retained |

**DimDate.csv** (one row per date)

| Column | Type | Definition |
|---|---|---|
| Date | date, PK | dteday, one per day |
| Year | whole number | Calendar year, verified against yr + 2011 |
| MonthNumber | whole number | Date month, verified against mnth |
| MonthName | text | Abbreviated month |
| YearMonth | text | YYYY-MM; chronological sort |
| MonthStart | date | First day in month |
| Quarter | text | Q1–Q4 calendar quarter |
| WeekdayNumber | whole number | 0 Sunday–6 Saturday |
| Weekday | text | English weekday name |
| SeasonCode | whole number | Source season retained |
| Season | text | Current UCI catalogue mapping, dates are consistent with it |
| IsHoliday | whole number | 0/1 from source |
| IsWorkingDay | whole number | 0/1 from source, verified against holiday and weekday |
| DayType | text | Working day / Non-working day |

**DimHour.csv**: Hour (whole number, PK, 0–23); HourLabel (text HH:00).

**DimWeather.csv**: WeatherID (whole number, PK, 1–4); Weather (text, simplified category labels).

**reports/unobserved_hours.csv**: UnobservedHour (local-naive clock date/hour label not represented in hour.csv). Diagnostic only; don't join as zero rental rows.

All counts refer to rentals, not necessarily distinct customers or bikes. Source metadata provides no timezone offsets, fleet capacity, pricing, station detail, or underlying individual rider records.
