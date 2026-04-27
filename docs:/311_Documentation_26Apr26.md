# Technical Documentation: NYC311 Inquiries Data

## Overview

This document provides technical documentation for the collection, processing, and analysis of utility-related NYC311 inquiry data from the New York City Open Data Portal. The data was obtained from the NYC 311 Call Center Inquiry dataset (Dataset ID: `wewp-mm3p`) and covers the period from January 2025 through December 2025 (24,717 filtered observations covering nine utility and energy assistance inquiry categories). .

---

## 1. Data Source

**Primary Source:** NYC Open Data Portal
**Data Type:** 311 Call Center Inquiry records
**Dataset:** NYC 311 Call Center Inquiry
**Dataset ID:** `wewp-mm3p`
**Time Period:** 2025
**Access Date:** February 2026
**Format:** CSV (Comma-Separated Values)

**Dataset Landing Page:**
`https://data.cityofnewyork.us/City-Government/311-Call-Center-Inquiry/wewp-mm3p`

The NYC 311 Call Center Inquiry dataset contains records of non-emergency service requests and inquiries made to New York City's 311 call center. Each record represents a single call or inquiry made by a New York City resident or entity. These records are publicly accessible through the NYC Open Data Portal.

**Key Variables Used in Analysis:**
- **UNIQUE_ID** — Unique identifier for each call record (Integer)
- **DATE** — Date of call in MM/DD/YYYY format (Character)
- **TIME** — Time of call in HH:MM:SS format (Character)
- **DATE_TIME** — Combined date and time stamp (Character)
- **INQUIRY_NAME** — Type of inquiry or service request (Character)
- **BRIEF_DESCRIPTION** — Additional details about the inquiry (Character)

**Variables Not Available in 2025 Dataset:**
- **AGENCY**, **AGENCY_NAME**, **CALL_RESOLUTION** — These columns contained no data (100% missing) in the 2025 dataset and were excluded from analysis.

---

## 2. Data Collection Methodology

### 2.1 Manual Portal-Side Filtering

The 2025 dataset contains roughly 3.8 million records. As such, filtering was performed directly on the NYC Open Data portal prior to data download. Two filters were applied through the portal interface:
1. Calendar year restricted to 2025
2. `INQUIRY_NAME` restricted to nine utility and energy assistance categories (listed in §2.2)

The filtered subset was then exported as a single CSV file, `filtered_data.csv`, containing 24,717 records.

### 2.2 Filtering Criteria and Research Focus

#### Target Inquiry Categories
The following nine inquiry categories were selected based on their relevance to utility services and energy assistance:

1. **Electric Service and Billing** — Inquiries related to electric utility service and billing issues
2. **Emergency HEAP Benefit** — Emergency Home Energy Assistance Program benefits
3. **Essential Plan Cooling Program** — Cooling assistance for eligible residents
4. **Gas Service and Billing** — Inquiries related to gas utility service and billing issues
5. **HEAP Clean and Tune Benefit** — Heating system maintenance assistance under Home Energy Assistance Program
6. **HEAP Cooling Assistance** — Cooling equipment and assistance under Home Energy Assistance Program
7. **HEAP Emergency Benefit** — Emergency energy assistance under Home Energy Assistance Program
8. **HEAP Energy Assistance** — General energy assistance under Home Energy Assistance Program
9. **HEAP Heating Equipment Repair or Replacement (HERR) Benefit** — Heating equipment repair or replacement assistance under Home Energy Assistance Program

#### Selection Rationale
These inquiry types were selected because they:
- Directly relate to utility service provision and billing
- Represent energy assistance programs available to low-income residents
- Indicate potential energy burden or disconnection risk
- Align with the thesis focus on utility disconnection policies during extreme weather

---

## 3. Analytic Workflow Overview

After portal-side filtering produces `filtered_data.csv`, a single combined R script performs date parsing, derived-variable creation, tabular output generation, and visualization. The analysis script is:

- `callcenter_8Apr26.R` — date parsing, derived temporal variables, tabular outputs, and visualizations

The script reads the filtered CSV, parses dates, creates derived month and day-of-week variables, writes eight tabular CSVs and a text summary, and generates three high-quality PNG visualizations to a `visualizations/` subdirectory.

---

## 4. Software Environment

**Required Packages:**
- `dplyr` — data manipulation
- `tidyr` — data reshaping (pivot tables)
- `ggplot2` — visualization
- `scales` — axis and label formatting

**R version:** 2024.09.1+394 (2024.09.1+394).

---

## 5. Data Cleaning and Standardization

### 5.1 Inquiry Data Processing (`callcenter_8Apr26.R`)

#### Input File
- **Filename:** `filtered_data.csv`
- **Records:** 24,717 observations across nine inquiry categories
- **Time period:** January 2025 – December 2025
- **Source:** Output of manual filtering on NYC Open Data (see §2.1)

#### Cleaning Operations

**Date parsing.** The `DATE` column is provided in MM/DD/YYYY format and stored as character type. The script converts it to R's `Date` class for temporal analysis:

```r
dates <- as.Date(data$DATE, format = "%m/%d/%Y")
data$date_parsed <- dates
```

**Derived temporal variables.** Two derived variables are created from the parsed dates.

*Month variable* (YYYY-MM format, e.g., "2025-01"):
```r
data$month <- format(dates, "%Y-%m")
```

*Day-of-week variable*, stored as an ordered factor to ensure chronological rather than alphabetical sorting in outputs:
```r
data$day_of_week <- weekdays(dates)
day_order <- c("Sunday", "Monday", "Tuesday", "Wednesday",
               "Thursday", "Friday", "Saturday")
data$day_of_week <- factor(data$day_of_week, levels = day_order, ordered = TRUE)
```

**Quality checks.** After parsing, the script computes missing-value counts for all columns of `filtered_data.csv`. Results from the 24,717-record filtered dataset:

| Column | Missing | % Missing |
|---|---|---|
| UNIQUE_ID | 0 | 0% |
| DATE | 0 | 0% |
| TIME | 0 | 0% |
| DATE_TIME | 0 | 0% |
| INQUIRY_NAME | 0 | 0% |
| BRIEF_DESCRIPTION | 0 | 0% |
| AGENCY | 24,717 | 100% |
| AGENCY_NAME | 24,717 | 100% |
| CALL_RESOLUTION | 24,717 | 100% |

The core variables required for temporal and categorical analysis (date, time, inquiry type) are 100% complete. The absence of agency and resolution data necessitated focusing the analysis on temporal patterns and inquiry-type distributions rather than agency-level outcomes.

#### Tabular Output Files
The script generates eight CSV files and one text summary, written to the working directory.

*Inquiry-level outputs:*
1. **`unique_inquiry_names.csv`** — Sorted list of the nine unique inquiry names present in the filtered dataset.
2. **`inquiry_name_frequency.csv`** — Frequency counts for each of the nine inquiry types, sorted by volume.

*Aggregate temporal outputs:*
3. **`calls_by_month.csv`** — Total monthly call volume across all nine inquiry types (12 rows, one per month of 2025).
4. **`calls_by_day_of_week.csv`** — Total call volume by day of the week, with days ordered Sunday through Saturday.

*Inquiry-specific temporal outputs (cross-tabulations):*
5. **`inquiry_by_month.csv`** — Long format: one row per inquiry type × month combination, with call counts.
6. **`inquiry_by_month_PIVOT.csv`** — Wide format pivot table with inquiry types as rows and months as columns. Generated via `tidyr::pivot_wider` with `values_fill = 0`.
7. **`inquiry_by_day_of_week.csv`** — Long format: one row per inquiry type × day-of-week combination.
8. **`inquiry_by_day_of_week_PIVOT.csv`** — Wide format pivot table with inquiry types as rows and days of the week as columns.

*Summary file:*
9. **`summary_statistics.txt`** — Text-format summary report including timestamp, record and column counts, structural overview (`str()`), and `summary()` output for the dataset.

---

## 6. Visualization Methodology

After data processing, the script generates a set of publication-quality visualizations using `ggplot2`. All plots are written to a `visualizations/` subdirectory.

### 6.1 Shared Visualization Conventions

**Theme.** A custom theme is applied globally via `theme_set()` at the start of the visualization section. Specifications:
- Base font: Helvetica Neue, 12pt
- Bold plot titles (14pt); plain-weight axis titles (10pt)
- Legend positioned at the bottom of the plot
- Light gray major gridlines (`#E5E5E5`-equivalent), no minor gridlines
- Cream-colored panel background (`#FCF9F3`) against a white plot background
- Caption styled in gray (`#666666`-equivalent), left-aligned, 9pt

**Export specifications.** All plots are saved as PNG at 300 dpi with white backgrounds for print reproduction.

**Standard caption.** All plots carry the source attribution: *"Source: NYC Open Data | Author: Emilia Charno (MIT DUSP)."*

### 6.2 Color Palette

A consistent color palette is defined at the top of the visualization section and reused across plots:
- Monthly volume: `#0891b2` (cyan)
- Inquiry distribution: `#059669` (green)
- Top-3 temporal trend lines: `#1e3a8a`, `#0d9488`, `#3b82f6` (navy, teal, blue), assigned dynamically to whichever inquiry types appear in the top three by volume

### 6.3 Inquiry Visualizations

Three PNG files are generated by `callcenter_8Apr26.R`. The standard caption (§6.1) appears on all three plots.

| # | Output File | Plot Type | Dimensions | Encoding | Color |
|---|---|---|---|---|---|
| 1 | `visualizations/01_monthly_call_volume.png` | Bar chart, twelve bars (one per month of 2025) | 12 × 6 in at 300 dpi | x = month (YYYY-MM, rotated 45°); y = total filtered call volume; bar labels show comma-formatted counts above each bar | `#0891b2` (cyan) |
| 2 | `visualizations/03_inquiry_type_distribution.png` | Horizontal bar chart, nine bars (one per inquiry type), sorted descending by volume | 12 × 8 in at 300 dpi | y = inquiry type (reordered by count); x = total calls; bar labels show count and percentage of filtered total | `#059669` (green) |
| 3 | `visualizations/05_top_inquiries_temporal_trend.png` | Line-with-points plot, three series | 12 × 6 in at 300 dpi | x = month (formatted as date, monthly breaks, abbreviated month labels); y = monthly call count; one line per inquiry type | `#1e3a8a`, `#0d9488`, `#3b82f6` (navy, teal, blue), assigned dynamically |

**Series selection for Plot 3.** The top three inquiry types are determined by ranking the `inquiry_name_frequency` table, ensuring the plot reflects whichever categories actually have the highest volume rather than hardcoded names.

---

## 7. Data Quality Assurance

### 7.1 Completeness Checks
- **Missing-value analysis:** systematic scan for missing values across all columns of `filtered_data.csv`, with results reported in §5.1 and in the script console output.
- **Date parsing verification:** the script confirms 100% successful date parsing using American date format (`%m/%d/%Y`).
- **Categorical completeness:** the nine inquiry categories applied as portal-side filters were verified post-download by reading and sorting `unique_inquiry_names.csv`.

### 7.2 Data Validation
- **Range checks:**
  - Call counts: non-negative integers
  - Months represented: all 12 calendar months of 2025
  - Days of the week: all seven days represented in chronological order
- **Logical consistency:**
  - Sum of monthly call counts equals total filtered records (24,717)
  - Sum of day-of-week call counts equals total filtered records
  - Inquiry-by-month pivot row totals match `inquiry_name_frequency.csv` totals
  - Inquiry-by-day-of-week pivot row totals match `inquiry_name_frequency.csv` totals

### 7.3 Statistical Summary
The script generates a `summary_statistics.txt` file (described in §5.1) that captures timestamp, record and column counts, structural overview via `str()`, and a full `summary()` output for the dataset.

---

## 8. Final Dataset Specifications

### Filtered Inquiry Data
- **Input file:** `filtered_data.csv`
- **Tabular outputs:** 8 CSV files plus 1 text summary (listed in §5.1)
- **Observations:** 24,717 individual call records (January 2025 – December 2025)
- **Variables:** 9 in source (6 with data, 3 fully missing); 3 derived columns added by the script (`date_parsed`, `month`, `day_of_week`)
- **Numeric precision:**
  - Call counts in tabular outputs: integer (0 decimal places)
  - No percentage or financial fields in this dataset

---

## 9. Reproducibility

### File Structure
```
project/
├── data/
│   └── filtered_data.csv                # Filtered input from NYC Open Data
├── scripts/
│   └── callcenter_8Apr26.R              # Date parsing, tabular outputs, visualizations
└── output/
    ├── unique_inquiry_names.csv
    ├── inquiry_name_frequency.csv
    ├── calls_by_month.csv
    ├── calls_by_day_of_week.csv
    ├── inquiry_by_month.csv
    ├── inquiry_by_month_PIVOT.csv
    ├── inquiry_by_day_of_week.csv
    ├── inquiry_by_day_of_week_PIVOT.csv
    ├── summary_statistics.txt
    └── visualizations/                  # 3 PNG files
        ├── 01_monthly_call_volume.png
        ├── 03_inquiry_type_distribution.png
        └── 05_top_inquiries_temporal_trend.png
```

### Execution Sequence
1. Navigate to the NYC 311 Call Center Inquiry dataset on NYC Open Data (`wewp-mm3p`).
2. Apply portal-side filters: calendar year = 2025; `INQUIRY_NAME` restricted to the nine categories listed in §2.2.
3. Export the filtered subset as CSV and save as `filtered_data.csv` in the working directory.
4. Install the four required R packages (§4).
5. `Rscript scripts/callcenter_8Apr26.R` — clean data, generate 8 CSVs, 1 text summary, and 3 visualizations.

All processing is contained within the script; no manual data manipulation is performed between download and final outputs.

### Performance
The script completes in approximately under 1 minute on standard hardware, with the following approximate breakdown for the 24,717-record filtered dataset:
- Data loading and date parsing: under 5 seconds
- Tabular output generation: under 30 seconds
- Visualization generation: 10–20 seconds

Approximately 100 MB of free disk space is sufficient for the filtered CSV plus all outputs and visualizations.

---

## 10. Data Limitations and Considerations

### 10.1 Known Limitations
- **Missing agency and resolution data.** The `AGENCY`, `AGENCY_NAME`, and `CALL_RESOLUTION` fields contained no data in the 2025 dataset.
- **Reliance on 311 categorization.** The analysis depends on the accuracy and consistency of NYC311's inquiry categorization, which is assigned by call center operators at the point of intake.
- **Single-year temporal scope.** Analysis is limited to calendar year 2025 and cannot capture multi-year trends or changes without additional data input.
- **Selection effects in 311 data.** 311 calls represent only residents who proactively contacted the city for assistance. The dataset may underrepresent residents who are unaware of available programs, who face language or access barriers, or who contact other entities directly rather than 311.

### 10.2 Methodological Considerations
- **Seasonality.** Utility and HEAP inquiries are expected to exhibit pronounced seasonal patterns tied to heating and cooling demand.
- **Policy context.** Changes in utility disconnection policies, HEAP eligibility rules, or benefit levels during 2025 may influence call volumes independently of underlying need.

### 10.3 Validity Considerations
- **Proxy measure.** 311 call volume serves as a proxy for energy insecurity and utility service issues but does not directly measure disconnections, arrears, or shutoffs.
- **Response bias.** Call volume may be influenced by public awareness campaigns, media coverage, or referrals from other agencies rather than reflecting underlying need alone.

---

## 11. Data Dictionary

### Filtered Inquiry Variables (`filtered_data.csv` and derived columns)

| Variable Name | Data Type | Unit | Description |
|---|---|---|---|
| `UNIQUE_ID` | Integer | — | Unique identifier for each call record |
| `DATE` | Character | MM/DD/YYYY | Date of call as recorded in source |
| `TIME` | Character | HH:MM:SS | Time of call as recorded in source |
| `DATE_TIME` | Character | — | Combined date and time stamp |
| `INQUIRY_NAME` | Character | — | Type of inquiry or service request (one of the nine filtered categories) |
| `BRIEF_DESCRIPTION` | Character | — | Additional details about the inquiry |
| `AGENCY` | — | — | Empty in 2025 dataset (100% missing) |
| `AGENCY_NAME` | — | — | Empty in 2025 dataset (100% missing) |
| `CALL_RESOLUTION` | — | — | Empty in 2025 dataset (100% missing) |
| `date_parsed` | Date | YYYY-MM-DD | Derived: `DATE` parsed to `Date` class |
| `month` | Character | YYYY-MM | Derived: month-year string from `date_parsed` |
| `day_of_week` | Ordered factor | Sun–Sat | Derived: day-of-week, ordered Sunday through Saturday |

---

## 12. Citation

This dataset was compiled from publicly available NYC Open Data:

> NYC Open Data. (2026). *311 Call Center Inquiry*. Retrieved February 2026, from https://data.cityofnewyork.us/City-Government/311-Call-Center-Inquiry/wewp-mm3p

---

## Appendix A: Connection to Thesis Research Questions

This data analysis supports the thesis research questions in the following ways:

1. **Identifying temporal patterns.** Aggregate and inquiry-specific temporal outputs reveal when residents seek utility and energy assistance, enabling correlation with extreme temperature events, the November–April cold weather period, and the unprotected summer period.

2. **Characterizing assistance types.** The distribution across the nine inquiry categories — spanning billing issues and HEAP programs — provides insight into the specific challenges residents face and how these vary seasonally.

3. **Evidence of protection gaps.** Comparison of HEAP and billing-related call patterns during the cold weather period versus the summer period helps assess whether legal protection from disconnection eliminates energy insecurity, or whether residents continue to seek assistance regardless.

4. **Complementing utility data.** The 311 call data complements Con Edison disconnection and arrears data by capturing assistance-seeking behavior in real time, surfacing energy insecurity that may not yet appear in formal disconnection records.

5. **Seasonal pattern testing.** The monthly cross-tabulation by inquiry type enables direct testing of hypotheses about winter heating assistance demand, summer cooling assistance gaps, and whether billing assistance requests cluster around extreme temperature periods.

6. **Establishing baseline volume.** The 24,717 utility and HEAP calls in 2025 establish a baseline for the volume and seasonal distribution of energy assistance needs in New York City, against which future years and policy changes can be compared.

---

## Appendix B: Data Access

### B.1 Public Data Source
All data used in this analysis is publicly available through NYC Open Data:
- **Portal:** `https://opendata.cityofnewyork.us/`
- **Dataset:** 311 Call Center Inquiry
- **Direct link:** `https://data.cityofnewyork.us/City-Government/311-Call-Center-Inquiry/wewp-mm3p`

---

## Appendix C: Key Terms and Definitions

**NYC311** — New York City's non-emergency service request hotline and information system.

**HEAP** — Home Energy Assistance Program. A federally funded, state-administered program that provides assistance with heating and cooling costs to eligible low-income households.

**HERR** — Heating Equipment Repair or Replacement. A HEAP sub-benefit covering repair or replacement of primary heating equipment.

**Inquiry type** — The categorization assigned to each 311 call based on the nature of the service request, as recorded in the `INQUIRY_NAME` field.

**Temporal analysis** — Analysis of patterns over time, including monthly trends and day-of-week patterns.

**Utility disconnection** — The cessation of electric or gas service to a residential customer, typically due to non-payment.

**Cold Weather Period** — In New York, statutory and regulatory protections (HEFPA and PSC rules) restricting residential utility disconnections during the cold weather period, generally November 1 through April 15.

---

*Document prepared by: Emilia Charno*
*Date: April 2026*
*Thesis: Deadly Temperatures*
*Institution: MIT Department of Urban Studies and Planning*
