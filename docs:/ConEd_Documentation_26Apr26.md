# Technical Documentation: Consolidated Edison, Inc. Utility Collection Data

## Overview

This document provides technical documentation for the collection, processing, cleaning, and visualization of residential utility collection data from Consolidated Edison Company of New York, Inc. (Con Edison). The data was obtained from monthly customer collection and sales reports filed with the New York State Department of Public Service (NYSDPS, Case 91-M-0744) and covers the period from January 2016 through December 2025 (120 monthly observations).

---


## 1. Data Source

**Primary Source:** New York State Department of Public Service — Document and Matter Management (NYSDPS-DMM)
**Data Type:** Monthly residential customer collection and sales reports
**Utility:** Consolidated Edison Company of New York, Inc.
**Filing Requirement:** Case 91-M-0744 (Monthly Customer Collection and Sales Reports)

Con Edison submits standardized monthly reports containing residential customer collection and sales data. These reports are publicly accessible through the NYSDPS-DMM Matter Master database.

---

## 2. Data Collection Methodology

### 2.1 Automated Data Extraction

The initial data collection employed a three-stage automated pipeline using Python:

#### Stage 1: HTML Parsing (`parse.py`)
- **Purpose:** Extract document metadata and download links from NYSDPS-DMM Matter Master HTML files
- **Process:**
  - Parse HTML structure using the BeautifulSoup library
  - Identify documents matching target utility company
  - Extract metadata: document ID, filing date, document type, company name, and filename
  - Export structured metadata to CSV (`documents.csv`)
- **Output:** Master index of all available collection reports

#### Stage 2: Document Download (`download.py`)
- **Purpose:** Bulk download Excel files from NYSDPS-DMM servers
- **Process:**
  - Read document URLs from metadata CSV
  - Download files with progress tracking
  - Filter for Excel files (.xlsx, .xls)
  - Implement error handling and retry logic
- **Output:** Local repository of raw Excel collection reports

#### Stage 3: Data Consolidation (`process.py`)
- **Purpose:** Extract standardized data tables from Excel reports
- **Process:**
  - Filter for target utility company
  - Access the second worksheet of each Excel file
  - Locate the "Residential Customer Collection Data" section
  - Locate the "Residential Sales Collection Data" section
  - Extract table headers and data rows
  - Add company identifier and reporting month to each record
  - Consolidate into two large CSV files
- **Output:**
  - `con_customers.csv` — residential customer collection metrics
  - `con_sales.csv` — residential sales collection metrics

### 2.2 Manual Data Completion

The automated extraction pipeline encountered inconsistencies in report formatting that resulted in missing data for certain months. To ensure data completeness:

- **Process:** Manual review of original Excel files
- **Action:** Hand-entry of missing values directly into the consolidated CSV files
- **Documentation:** A `Manual?` flag column was added to track manually entered records
- **Quality control:** Cross-verification against original source documents

---

## 3. Analytic Workflow Overview

After the Python pipeline produces `con_customers.csv` and `con_sales.csv`, a single combined R script per dataset performs cleaning, derived-variable creation, and visualization generation. The two analysis scripts are:

- `con_customers_script_viz_8Apr26.R` — customer collection cleaning and visualization
- `con_sales_script_viz_8Apr26.R` — sales collection cleaning and visualization

Each script reads the corresponding raw CSV, standardizes column names and numeric formats, computes derived variables, writes a cleaned CSV, and generates a set of high-quality PNG visualizations to a `visualizations/` subdirectory.

---

## 4. Software Environment

**Required Packages:**
- `dplyr` — data manipulation
- `ggplot2` — visualization
- `scales` — axis and label formatting
- `tidyr` — data reshaping (used in `con_customers_script_viz_8Apr26.R`)

**R version:** 2024.09.1+394 (2024.09.1+394).

**Python (collection pipeline only):** Version 3.11.10 with `pandas`, `BeautifulSoup4`, and `requests`.

---

## 5. Data Cleaning and Standardization

### 5.1 Customer Collection Cleaning (`con_customers_script_viz_8Apr26.R`)

#### Input File
- **Filename:** `con_customers.csv`
- **Records:** 120 monthly observations
- **Time period:** January 2016 – December 2025

#### Data Fields (Pre-Cleaning)
| Field Name | Description | Original Format |
|---|---|---|
| Company | Utility company name | Text |
| Year_Month | Reporting period | YYYY-MM |
| Filename | Source Excel file | Text |
| Residential Customers | Total residential customer count | Text with commas |
| Arrears > 60 Days | Accounts in arrears over 60 days | Text with commas |
| FTN's Issued | Final termination notices issued | Text with commas |
| Accounts Terminated | Number of terminated accounts | Text with commas |
| % of accts terminated | Termination rate | Mixed (decimal / scientific / percentage) |
| Active DPA's | Active deferred payment agreements | Text with commas |
| Uncollectibles | Uncollectible account balances | Text with dollar signs and commas |
| Manual? | Data entry method flag | Text (Y/N) |

#### Cleaning Operations

**Read with all columns as character.** The script uses `read.csv(..., colClasses = "character", check.names = TRUE)` to prevent R from coercing numeric strings prematurely. `check.names = TRUE` causes R to convert spaces and special characters in headers to periods.

**Column name standardization** is applied via successive `gsub` operations:
1. Convert all names to lowercase
2. Replace periods with underscores
3. Collapse repeated underscores to a single underscore
4. Strip trailing underscores

This produces names such as `residential_customers`, `arrears_60_days`, `ftn_s_issued`, `accounts_terminated`, `x_of_accts_terminated`, `active_dpa_s`, and `uncollectibles`.

**Column resolution by pattern matching.** Rather than hardcoding final column names, the script identifies columns of interest using `grep()` patterns (e.g., `grep("residential.*customer", colnames(data))`). This allows the cleaning logic to remain robust to minor variations in source-file naming.

**Numeric field cleaning.** A `clean_to_numeric()` helper function strips dollar signs, commas, and quotation marks, then coerces to numeric. The following columns are cleaned this way and rounded to zero decimal places:
- `residential_customers`
- `arrears_60_days`
- `ftn_s_issued`
- `accounts_terminated`
- `active_dpa_s`
- `uncollectibles`

**Percentage field normalization.** The `% of accts terminated` column required special handling because the source data contained three different formats:
- Decimal format (e.g., `0.004001475`)
- Scientific notation (e.g., `7.35E-05`)
- Percentage format (e.g., `0.14%`)

A `clean_percentage()` helper applies conditional conversion logic: values containing a `%` symbol are treated as already in percentage points, while values without one are interpreted as decimals and multiplied by 100. The result is rounded to two decimal places. Sample transformation:

| Raw value | Treatment | Cleaned value |
|---|---|---|
| `"0.31%"` | Has `%` — preserve | 0.31 |
| `"0.004001475"` | No `%` — multiply by 100 | 0.40 |
| `"0.008832157"` | No `%` — multiply by 100 | 0.88 |
| `"7.35E-05"` | No `%` — multiply by 100 | 0.01 |

**Temporal standardization.** The `year_month` column is converted to `Date` format by appending `-01` and parsing as YYYY-MM-DD. This sets all observations to the first day of their reporting month.

**Quality checks.** After cleaning, the script reports the number of missing values per numeric column and prints a sample of the cleaned data for visual inspection.

#### Output File
- **Filename:** `con_customers_CLEANED.csv`
- **Records:** 120 observations
- **Format:** Comma-separated values with standardized data types

### 5.2 Sales Collection Cleaning (`con_sales_script_viz_8Apr26.R`)

#### Input File
- **Filename:** `con_sales.csv`
- **Records:** 120 monthly observations

#### Data Fields (Pre-Cleaning)
| Field Name | Description | Original Format |
|---|---|---|
| Company | Utility company name | Text |
| Year_Month | Reporting period | YYYY-MM |
| Filename | Source Excel file | Text |
| Residential Sales | Total residential sales volume | Text with dollar signs and commas |
| Arrears > 60 Days | Sales in arrears over 60 days | Text with dollar signs and commas |
| FTN's Issued | Sales associated with FTNs | Text with dollar signs and commas |
| Accounts Terminated | Sales from terminated accounts | Text with dollar signs and commas |
| Average Res. Sales | Mean sales per residential customer | Text with dollar signs and commas |
| Active DPA's | Sales under deferred payment agreements | Text with dollar signs and commas |
| Uncollectibles | Uncollectible sales amounts | Text with dollar signs and commas |

#### Cleaning Operations

The sales script applies the same column-name standardization, character-mode reading strategy, and `grep()`-based column resolution used in the customer script. The numeric `clean_to_numeric()` helper is identical.

All numeric columns are rounded to zero decimal places with one exception: **`average_res_sales` is rounded to two decimal places** because it represents per-customer dollar amounts.

The `year_month` column is converted to `Date` format using the same first-of-month convention as the customer script.

#### Derived Variable: Uncollectibles-to-Sales Ratio
After cleaning, the script computes a derived variable:
```r
data$uncollectibles_to_sales_ratio <- data[[uncoll_col]] / data[[res_sales_col]]
```
This ratio is retained in the cleaned output file and reported with summary statistics (minimum, maximum, mean, median) at six decimal places of precision.

#### Output File
- **Filename:** `con_sales_CLEANED.csv`
- **Records:** 120 observations
- **Format:** Comma-separated values with standardized data types

---

## 6. Visualization Methodology

After cleaning, both scripts generate a set of publication-quality visualizations using `ggplot2`. All plots are written to a `visualizations/` subdirectory created at runtime.

### 6.1 Shared Visualization Conventions

**Theme.** A custom theme is applied globally via `theme_set()` at the start of the visualization section. Specifications:
- Base font: Helvetica Neue, 12pt
- Bold plot titles (14pt); plain-weight axis titles (10pt)
- Legend positioned at the bottom of the plot
- Light gray major gridlines (`#E5E5E5`-equivalent), no minor gridlines
- Cream-colored panel background (`#FCF9F3`) against a white plot background
- Caption styled in gray, left-aligned, 9pt

**Export specifications.** All plots are saved as PNG at 300 dpi with white backgrounds for print reproduction. Standard plot dimensions are 12 × 6 inches.

**Standard caption.** All plots carry the source attribution: *"Source: Department of Public Service - NYSDPS-DMM: Matter Master Case 91-M-0744 | Author: Emilia Charno (Massachusetts Institute of Technology Department of Urban Studies and Planning)."*

### 6.2 Cold Weather Period Shading

Both scripts overlay shaded rectangles on plots to mark the cold weather period. This is implemented through a helper function:

```r
create_moratorium_periods <- function(start_year, end_year) {
  periods <- data.frame()
  for (year in start_year:end_year) {
    periods <- rbind(periods, data.frame(
      xmin = as.Date(paste0(year, "-11-01")),
      xmax = as.Date(paste0(year + 1, "-04-15"))
    ))
  }
  return(periods)
}

moratorium_periods <- create_moratorium_periods(2016, 2025)
```

The function is called with `(2016, 2025)` to generate ten consecutive winter overlays spanning the full data range, each running from November 1 of one year through April 15 of the following year. The shaded periods are rendered via `geom_rect()` with fill color `#F6ECDA` (pale cream) and 75% alpha transparency, allowing the underlying data lines to remain visible. The cold weather period window corresponds to New York's Home Energy Fair Practices Act (HEFPA) enhanced residential disconnection protections during cold-weather months.

### 6.3 Customer Visualizations

Five PNG files are generated by `con_customers_script_viz_8Apr26.R`. All five are time-series plots with the cold winter period shading described in §6.2 and use date-formatted x-axes with annual breaks.

| # | Output File | Plot Type | Y-axis | Color |
|---|---|---|---|---|
| 1 | `ConEd_Customers_01_Terminations_TimeSeries.png` | Line + points, raw count | Accounts terminated | `#3d348b` (purple) |
| 2 | `ConEd_Customers_02_TerminationRate_TimeSeries.png` | Line + points, percentage | Termination rate (%) | `#7678ed` (light purple) |
| 3 | `ConEd_Customers_03_FTNs_Rate_TimeSeries.png` | Line + points, percentage | FTN rate as % of total customers | `#f7b801` (yellow) |
| 4 | `ConEd_Customers_04_Arrears_DPAs_Rate_TimeSeries.png` | Two-line, percentages | Arrears rate vs. DPA rate (% of total customers) | `#f18701` (orange) for arrears; `#f35b04` (red-orange) for DPAs |
| 5 | `ConEd_Customers_05_Arrears_Count_TimeSeries.png` | Line + points, raw count | Accounts in arrears > 60 days | `#f18701` (orange) |

The FTN rate (Plot 3), arrears rate, and DPA rate (Plot 4) are computed inline within the visualization section as percentage of total residential customers.

### 6.4 Sales Visualizations

Seven PNG files are generated by `con_sales_script_viz_8Apr26.R`. All seven are time-series plots with the cold weather period shading and use date-formatted x-axes with annual breaks. Dollar values are rendered in millions of USD where appropriate.

| # | Output File | Plot Type | Y-axis | Color |
|---|---|---|---|---|
| 1 | `ConEd_Sales_01_TotalSales_vs_Uncollectibles_TimeSeries.png` | Two-line, dollars (millions) | Residential sales vs. uncollectibles | `#0fa3b1` (teal) for sales; `#985277` (mauve) for uncollectibles |
| 2 | `ConEd_Sales_02_AvgSales_TimeSeries.png` | Line + points, dollars | Average sales per residential customer | `#0fa3b1` (teal) |
| 3 | `ConEd_Sales_03_Arrears_TimeSeries.png` | Line + points, dollars (millions) | Sales in arrears | `#f18701` (orange) |
| 4 | `ConEd_Sales_04_Uncollectibles_Percentage_TimeSeries.png` | Line + points, percentage | Uncollectibles as % of total sales | `#985277` (mauve) |
| 5 | `ConEd_Sales_05_Actual_vs_Potential_Sales.png` | Two-line, dollars (millions); potential dashed | Actual sales vs. potential sales (sales + uncollectibles) | `#0fa3b1` (teal) for actual; `#985277` (mauve) for potential |
| 6 | `ConEd_Sales_06_Collection_Efficiency.png` | Three-line, percentages | % in arrears, % under payment plans, % uncollectible | `#f18701` (orange), `#f35b04` (red-orange), `#985277` (mauve) |
| 7 | `ConEd_Sales_07_Uncollectibles_Ratio_TimeSeries.png` | Line + points, percentage | Uncollectibles-to-sales ratio (%) | `#985277` (mauve) |

The "potential sales" series in Plot 5 is computed as `residential_sales + uncollectibles`, representing what total revenue would be if no sales uncollectible.

---

## 7. Data Quality Assurance

### 7.1 Completeness Checks
- **Missing-value analysis:** systematic scan for `NA` values across all numeric columns after cleaning, reported in the script console output.
- **Temporal continuity:** verification of monthly sequence with no gaps across the 120-month series.
- **Manual entry verification:** cross-checked manually entered data against source documents.

### 7.2 Data Validation
- **Range checks:**
  - Customer counts: positive integers
  - Termination percentages: 0.00% to 100.00%
  - Dollar amounts: positive values
- **Logical consistency:**
  - Accounts terminated ≤ Residential customers
  - Arrears > 60 days ≤ Residential customers
  - FTN's issued ≥ Accounts terminated

### 7.3 Statistical Summary
The cleaning scripts generate descriptive statistics (minimum, maximum, mean, median) for the uncollectibles-to-sales ratio.

---

## 8. Final Dataset Specifications

### Customer Collection Data
- **File:** `con_customers_CLEANED.csv`
- **Observations:** 120 months (January 2016 – December 2025)
- **Variables:** 11
- **Numeric precision:**
  - Count variables: 0 decimal places
  - Termination percentage: 2 decimal places

### Sales Collection Data
- **File:** `con_sales_CLEANED.csv`
- **Observations:** 120 months (January 2016 – December 2025)
- **Variables:** 11 (10 raw + 1 derived `uncollectibles_to_sales_ratio`)
- **Numeric precision:**
  - Dollar amounts: 0 decimal places
  - Average sales: 2 decimal places
  - Uncollectibles-to-sales ratio: stored as floating point in CSV

---

## 9. Reproducibility

### File Structure
```
project/
├── data/
│   ├── documents.csv                    # Document metadata
│   ├── con_customers.csv                # Raw customer data
│   ├── con_sales.csv                    # Raw sales data
│   └── NYSDPS-DMM_Matter_Master.html    # Source HTML
├── scripts/
│   ├── parse.py                         # HTML parser
│   ├── download.py                      # Document downloader
│   ├── process.py                       # Data consolidator
│   ├── con_customers_script_viz_8Apr26.R   # Customer cleaning + visualization
│   └── con_sales_script_viz_8Apr26.R       # Sales cleaning + visualization
├── excel/
│   └── [Raw Excel collection reports]
└── output/
    ├── con_customers_CLEANED.csv        # Final customer data
    ├── con_sales_CLEANED.csv            # Final sales data
    └── visualizations/                  # 12 PNG files
        ├── ConEd_Customers_01_*.png ... ConEd_Customers_05_*.png
        └── ConEd_Sales_01_*.png ... ConEd_Sales_07_*.png
```

### Execution Sequence
1. `python scripts/parse.py` — extract document metadata
2. `python scripts/download.py` — download Excel files
3. Manual organization: move Excel files to `excel/` directory
4. `python scripts/process.py` — consolidate tabular data
5. Manual completion: fill missing values in CSV files
6. `Rscript scripts/con_customers_script_viz_8Apr26.R` — clean customer data and generate 5 visualizations
7. `Rscript scripts/con_sales_script_viz_8Apr26.R` — clean sales data and generate 7 visualizations

### Performance
Each R script completes in approximately 1–2 minutes on standard hardware, including roughly 30–60 seconds of visualization generation. Total disk footprint of the visualization outputs is approximately 8–10 MB.

---

## 10. Data Limitations and Considerations

### 10.1 Known Limitations
- **Format inconsistencies:** source Excel files exhibit structural variations across reporting periods, necessitating manual data completion.
- **Reporting lag:** data reflects submission dates, which may differ from actual collection-period end dates.
- **Percentage encoding:** the original termination-rate field contained mixed formats requiring algorithmic normalization.

### 10.2 Assumptions
- Manual data entry assumed accurate transcription from source documents.
- Date standardization assumes the first day of the reporting month.
- Dollar rounding to whole numbers assumes cent-level precision is unnecessary for analysis (with `average_res_sales` retained at two decimal places as an exception).

### 10.3 Data Reliability
- All data sourced from official regulatory filings.
- Cross-validated against original source documents.
- Standardized cleaning procedures applied consistently across all observations.

---

## 11. Data Dictionary

### Customer Collection Variables (`con_customers_CLEANED.csv`)

| Variable Name | Data Type | Unit | Description |
|---|---|---|---|
| `company` | Text | — | Utility company identifier |
| `year_month` | Date | YYYY-MM-DD | First day of reporting month |
| `filename` | Text | — | Source Excel filename (NA if manual) |
| `residential_customers` | Integer | Count | Total residential customer accounts |
| `arrears_60_days` | Integer | Count | Accounts with arrears exceeding 60 days |
| `ftn_s_issued` | Integer | Count | Final termination notices issued during month |
| `accounts_terminated` | Integer | Count | Accounts terminated during month |
| `x_of_accts_terminated` | Numeric | Percentage points | Termination rate (accounts terminated ÷ residential customers × 100) |
| `active_dpa_s` | Integer | Count | Active deferred payment agreements at month end |
| `uncollectibles` | Integer | Count | Accounts charged as uncollectible |
| `manual` | Text | Y/N | Data entry method indicator |

### Sales Collection Variables (`con_sales_CLEANED.csv`)

| Variable Name | Data Type | Unit | Description |
|---|---|---|---|
| `company` | Text | — | Utility company identifier |
| `year_month` | Date | YYYY-MM-DD | First day of reporting month |
| `filename` | Text | — | Source Excel filename (NA if manual) |
| `residential_sales` | Integer | USD | Total residential sales volume |
| `arrears_60_days` | Integer | USD | Sales associated with accounts in arrears > 60 days |
| `ftn_s_issued` | Integer | USD | Sales associated with FTN issuance |
| `accounts_terminated` | Integer | USD | Sales from terminated accounts |
| `average_res_sales` | Numeric | USD | Mean sales per residential customer (2 decimal places) |
| `active_dpa_s` | Integer | USD | Sales under active deferred payment agreements |
| `uncollectibles` | Integer | USD | Sales amounts charged off as uncollectible |
| `uncollectibles_to_sales_ratio` | Numeric | Decimal ratio | Derived: `uncollectibles ÷ residential_sales` |

---

## 12. Citation

This dataset was compiled from publicly available regulatory filings:

> New York State Department of Public Service. (2016-2025). *Monthly Collection and Sales Reports, Case 91-M-0744.* Consolidated Edison Company of New York, Inc. Retrieved from New York State Department of Public Service — Document and Matter Management (NYSDPS-DMM).

---

## Appendix A: Sample Data Transformations

### Example: Percentage Field Normalization

**Before cleaning:**
```
Row 1: "0.31%"           → has % symbol
Row 2: "0.004001475"     → decimal format
Row 3: "0.008832157"     → decimal format
Row 4: "7.35E-05"        → scientific notation
```

**After cleaning:**
```
Row 1: 0.31              → preserved as-is (already in percentage points)
Row 2: 0.40              → converted: 0.004001475 × 100 = 0.40
Row 3: 0.88              → converted: 0.008832157 × 100 = 0.88
Row 4: 0.01              → converted: 0.0000735 × 100 = 0.01
```

All values now represent percentage points, rounded to two decimal places.

---

*Document prepared by: Emilia Charno*
*Date: April 30, 2026*
*Thesis: Deadly Temperatures*
*Institution: MIT Department of Urban Studies and Planning*
