# Power BI Customer Churn Project

I worked through a customer churn case study for Databel, a fictional telecom provider, using a single CSV of 6,687 customers (usage, plans, charges, demographics, contract and payment details, and why churned customers left). I cleaned the data in Power Query, added DAX measures and calculated columns, and built a four-page report that explains how many customers are leaving, why they leave, and which groups churn the most.

The focus is the analysis and the report design: turning one flat table into clear churn metrics, then laying the findings out across pages with a consistent custom theme.

**Skills shown:** Power Query (M), DAX measures and calculated columns, binning and grouping, report design, custom report themes, maps and slicers.

## Report

| Page | What it shows |
|---|---|
| **Overview** | KPI cards for total customers, churned customers and churn rate; churn by category (donut); why customers leave (churn reason); customers by contract type; churn rate by state (map) |
| **Age Groups** | An Account Length slicer; churn rate by 5-year age band; group plans: average monthly charge (columns) vs churn rate (line) by number of customers in the group |
| **Extra Charges** | KPI cards for average extra data charges and average extra international charges; churn rate with vs without an unlimited data plan; churn rate by data consumption band, split by unlimited data plan |
| **Insights** | KPI cards for total and average customer service calls; Contract Category and Payment Method slicers; account length vs churn rate by payment method and contract category (scatter); service calls for churned vs retained customers; churn rate and service calls by state (map); average service calls by state |

All pages are 1920×1080 with a navy header banner (title and one-line summary), white visual cards on a light grey canvas, and a title and subtitle on every visual.

### Theme

The report uses a custom theme, **Churn Executive** (`ChurnExecutive2026.json`), on top of the Fluent 2 base theme:

- Light grey canvas (`#F1F5F9`) with white cards, subtle borders, 10px rounded corners and a light shadow
- Navy (`#1E3A5F`) for headers, blue (`#2563EB`) and teal (`#0D9488`) for standard visuals, and rose (`#E11D48`) to highlight churn
- Segoe UI throughout, with 14pt semibold titles, 10pt grey subtitles and 28pt KPI callouts
- Faint gridlines, and data labels instead of value axes on bar and column charts

## Data

One table, `Databel - Data`, loaded from `Databel - Data.csv` (one row per customer, 6,687 rows).

| Area | Columns |
|---|---|
| Customer | `Customer ID`, `Gender`, `Age`, `Demographics`, `State`, `Phone Number` |
| Account | `Account Length (in months)`, `Contract Type`, `Contract Category`, `Payment Method`, `Group`, `Number of Customers in Group`, `Device Protection & Online Backup` |
| Usage | `Local Calls`, `Local Mins`, `Intl Calls`, `Intl Mins`, `Intl Active`, `Intl Plan`, `Avg Monthly GB Download`, `Unlimited Data Plan`, `Customer Service Calls` |
| Charges | `Monthly Charge`, `Total Charges`, `Extra Data Charges`, `Extra International Charges` |
| Churn | `Churned` (1/0), `Churn Category`, `Churn Reason` |

## Power Query

Techniques used to clean the CSV:

- Promoting headers and setting column types
- Renaming `Churn Label` to `Churned` and replacing `Yes`/`No` with `1`/`0`, so churn can be summed and averaged
- Adding a `Demographics` conditional column (`Under 30`, `Senior` for 65+, otherwise `Other`) to replace the separate `Under 30` and `Senior` flag columns
- Replacing `0` with `1` in `Number of Customers in Group`, so customers who are not on a group plan count as a group of one
- Adding a `Contract Category` column (`One Year` and `Two Year` → `Yearly`, `Month-to-Month` → `Monthly`)
- Reordering columns

## DAX

**Measures** (on `Databel - Data`):

| Measure | Formula |
|---|---|
| `Number of Customers` | `COUNT('Databel - Data'[Customer ID])` |
| `Number of Unique Customers` | `DISTINCTCOUNT('Databel - Data'[Customer ID])` |
| `Number of Churned Customers` | `SUM('Databel - Data'[Churned])` |
| `Churn rate` | `DIVIDE(SUM('Databel - Data'[Churned]), COUNTROWS('Databel - Data'))` |
| `Avg Customer Service Calls` | `AVERAGE('Databel - Data'[Customer Service Calls])` |
| `Avg Extra Data Charges` | `DIVIDE(SUM('Databel - Data'[Extra Data Charges]), [Number of Customers])` |
| `Avg Extra International Charges` | `DIVIDE(SUM('Databel - Data'[Extra International Charges]), [Number of Customers])` |

**Calculated columns:**

- `Age (bins)`: 5-year age bands, `INT('Databel - Data'[Age] / 5) * 5`
- `Grouped Consumption`: `Less than 5 GB`, `Between 5 and 10 GB` or `10 or more GB`, based on `Avg Monthly GB Download`
- `Churn Label`: `Yes`/`No` from `Churned`, used to compare churned and retained customers

## Key findings

From the dataset behind the report:

- **26.86% churn rate:** 1,796 of 6,687 customers churned.
- **Competitors are the main reason:** 805 churners (about 45%) left for a competitor; the top reasons were "Competitor made better offer" and "Competitor had better devices".
- **Contract length matters most:** month-to-month customers churn at about 46%, compared with about 11% on one-year and about 3% on two-year contracts.
- **Unlimited data plans churn more:** about 32% with an unlimited data plan vs about 16% without.
- **Service calls signal risk:** churned customers averaged about 2.4 customer service calls, compared with about 0.4 for retained customers.

## Setup

1. Install Power BI Desktop (a recent version).
2. Open `Customer Churn Analysis.pbip`.
3. The raw data (`Databel - Data.csv`) is included in this repo under `Data/`. The query uses an absolute file path from my machine, so refresh will fail until you point it at your local copy.
4. In Power BI Desktop, go to **Home → Transform data → Data source settings**.
5. Under **Data sources in current file**, select the source for `Databel - Data.csv` and choose **Change Source**.
6. Browse to `Data/Databel - Data.csv` in your cloned repo, select it, and confirm.
7. Refresh the data.

## Where to look

Everything is stored as plain text (PBIP/TMDL/PBIR), so it can be read without opening Power BI:

- Table, measures, calculated columns and Power Query code (in the `partition` block): `Customer Churn Analysis.SemanticModel/definition/tables/Databel - Data.tmdl`
- Report pages and visuals: `Customer Churn Analysis.Report/definition/pages/`
- Custom theme: `Customer Churn Analysis.Report/StaticResources/RegisteredResources/ChurnExecutive2026.json`
