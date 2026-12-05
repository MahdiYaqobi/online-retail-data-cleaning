# Online Retail: From Messy Transactions to Business Insights

*An end-to-end analytics portfolio project: cleaning a year of real retail transactions in Python, auditing the result before trusting it, and delivering the findings as a star-schema Power BI dashboard.*

---

## Contents

- [Project overview](#project-overview)
- [Business problem](#business-problem)
- [Dataset](#dataset)
- [Data cleaning and preparation](#data-cleaning-and-preparation)
- [Data model and star schema](#data-model-and-star-schema)
- [Power BI dashboard](#power-bi-dashboard)
- [Key business KPIs](#key-business-kpis)
- [What the analysis found](#what-the-analysis-found)
- [Tools and technologies](#tools-and-technologies)
- [Repository structure](#repository-structure)
- [Reproduce it yourself](#reproduce-it-yourself)
- [Limitations and assumptions](#limitations-and-assumptions)
- [What's next](#whats-next)
- [Credits and license](#credits-and-license)

## Project overview

This is a self-directed portfolio project built on a public dataset, not client or production work. It follows the full workflow of a real analytics engagement:

1. **Clean** a year of raw retail transactions into two analysis-ready tables (sales and returns).
2. **Audit** the cleaned data before trusting any number.
3. **Analyse** seven business questions in a notebook.
4. **Model and visualise** the result as a star-schema semantic model and a three-page Power BI report.

The goal is not just a dashboard, but a defensible one: every headline figure is traceable to a cleaning step or a documented assumption, and the row counts reconcile back to the raw 541,909 rows.

## Business problem

A UK-based online gift retailer has one year of raw transaction data. The raw file mixes sales, cancellations, returns, fees, manual adjustments and missing customer IDs, so a naive revenue figure would be wrong. The business needs answers it can act on:

- How is revenue trending, and what is driving the autumn peak?
- Which customers and products actually matter?
- Where is the revenue concentrated (customers, products, countries)?
- How large are cancellations, really, and how should they be measured?

The deliverable is a clean dataset, a validated analysis, and an interactive dashboard that presents the answers together with their caveats.

## Dataset

The [Online Retail dataset](https://archive.ics.uci.edu/dataset/352/online+retail) comes from the UCI Machine Learning Repository. It contains every transaction made between **1 December 2010 and 9 December 2011** by a UK-based online store that sells all-occasion gifts. The dataset documentation notes that many customers are wholesalers, which explains some very large order quantities.

It has **541,909 rows** and **8 columns**:

| Column | What it is |
|---|---|
| `InvoiceNo` | Invoice number. A leading `C` means the order was cancelled. |
| `StockCode` | Product code |
| `Description` | Product name |
| `Quantity` | Units per transaction |
| `InvoiceDate` | Date and time of the transaction |
| `UnitPrice` | Price per unit (in pounds sterling) |
| `CustomerID` | Customer identifier |
| `Country` | Customer's country |

Each row is a **product line**, not an order. One invoice can have many lines and one customer many invoices, which is why orders are counted as distinct `InvoiceNo` values throughout.

## Data cleaning and preparation

The cleaning notebook (`notebooks/data_cleaning.ipynb`) profiles the raw data first, then applies seven verified steps, printing a check after each one:

1. **Removed exact duplicates** (5,268 rows).
2. **Handled missing values** — missing `CustomerID` became `-1` (an explicit "unknown" marker, kept because the rows are real sales); 1,454 rows with no `Description` were dropped.
3. **Split out returns** into a separate table instead of deleting them.
4. **Removed `UnitPrice <= 0`** after inspecting sample rows (584 rows).
5. **Kept only genuine product codes** (five-digit codes or the `DCGS` line), renamed `EIRE` to `Ireland` (2,341 rows removed).
6. **Added features and persisted business rules** as columns rather than leaving them in notebook code: `TotalPrice`, the date parts, and flags such as `IsReversedOrder`, `IsKnownCustomer`, `ReturnType`, `IsReversalReturn` and `IsBigCancellationLine`.
7. **Validated the output** by re-checking the reconciliation, the reversal flags, the `EIRE` removal and the ID types.

| Stage | Rows |
|---|---|
| Raw data | 541,909 |
| After removing duplicates | 536,641 |
| After dropping missing descriptions | 535,187 |
| After splitting out returns | 525,462 |
| After removing zero or negative prices | 524,878 |
| **Final cleaned sales** (`online_retail_cleaned.csv`) | **522,537** |
| **Returns** (`online_retail_returns.csv`) | **9,725** |

The numbers reconcile: 522,537 sales + 9,725 returns + 9,647 rows removed along the way = 541,909. The cleaned sales file has 16 columns and the returns file 18, including the engineered flags.

## Data model and star schema

The Power BI semantic model is a **star schema**:

- **Fact tables:** `FactSales` and `FactReturns`.
- **Dimensions:** `DimDate`, `DimCustomer`, `DimProduct`, `DimCountry`.
- **Relationships:** each fact table joins to each dimension many-to-one (for example `FactSales[CustomerID]` → `DimCustomer[CustomerID]`), giving **eight direct fact-to-dimension relationships**, all active and single-direction. Power BI's auto-generated local date tables add three more, for eleven in total.
- **Measures:** all eleven measures live in `FactSales`.

The model is stored as text-based PBIP/TMDL files, so the schema, measures and Power Query expressions are all reviewable in git.

## Power BI dashboard

The report is a Power BI Project (PBIP) at [`power-bi/online retail.pbip`](power-bi/online%20retail.pbip), with three pages:

1. **Executive Overview** — the headline revenue, order and cancellation KPIs.
2. **Sales Analysis** — revenue over time, order timing and product performance.
3. **Customer & Product Analysis** — customer value and concentration, plus product-level detail.

### How to open the Power BI project

1. Install **Power BI Desktop**.
2. Open `power-bi/online retail.pbip`.
3. Set the `pProjectRoot` parameter (see [Reproduce it yourself](#reproduce-it-yourself)) and click **Refresh**.

The fact tables read the processed CSVs through a single Power Query text parameter, `pProjectRoot`, so no local path is hard-coded in the queries:

- `FactSales`: `pProjectRoot & "\data\processed\online_retail_cleaned.csv"`
- `FactReturns`: `pProjectRoot & "\data\processed\online_retail_returns.csv"`

## Key business KPIs

These values were verified against the refreshed semantic model. Each is a product-sales measure, not profit (there is no cost data).

| KPI | Value | Definition |
|---|---:|---|
| Gross Revenue | **£10,247,219.32** | Sum of `TotalPrice` over all cleaned product-sales lines, including the three reversed orders. |
| Analysis Revenue | **£9,962,596.12** | Gross revenue excluding the three reversed orders. Used across the trend, product, country and customer analysis. |
| Product Cancellation Value | **£230,247.96** | Absolute `TotalPrice` of `ReturnType = product_cancellation`, excluding the reversal invoices `C581484` and `C541433`. |
| Net Revenue | **£9,732,348.16** | Analysis revenue minus the product cancellation value. Product-only; not reduced by postage or fee refunds. |
| Total Orders | **19,770** | Distinct `InvoiceNo` values in the analysis scope. |
| Product Cancellation Invoices | **3,420** | Distinct product-cancellation invoices, excluding the two product reversal invoices. |
| Value Cancellation Rate | **2.3111%** | Product cancellation value ÷ analysis revenue. |
| Unit Cancellation Rate | **2.1237%** | 114,807 cancelled units ÷ 5,406,114 sold units. |
| Invoice Cancellation Ratio | **17.2989%** | 3,420 product-cancellation invoices ÷ 19,770 sales invoices. A ratio of cancellation invoices to sales invoices, **not** the share of orders cancelled. |

Two related sensitivities, kept separate from the headline: adding the two product reversal invoices back gives **4.6442%** of gross revenue, and also counting the manual reversal of 556444 gives **5.0245%**. A "whole returns file ÷ analysis revenue" figure of 8.9734% is a different metric, because the returns file also contains postage, fees and manual lines.

## What the analysis found

1. **The autumn peak is about more orders, not bigger ones.** November revenue (about £1.45M) was roughly double August's, while the number of orders doubled (1,339 to 2,751) and average order value stayed around £530–565.
2. **Returning customers drove the growth.** About 89% of the August-to-November revenue rise from identified customers came from customers who had already bought before.
3. **A small group of customers carries the business.** The top 1% of identified customers (43 people) bring in about 30% of identified revenue; the top 10% bring in about 60%.
4. **Revenue is spread across many products.** About 22% of products are needed to reach 80% of revenue, and the ten best sellers add up to only 8%. No single product dominates.
5. **The UK is the business, and the export numbers are fragile.** The UK is about 85% of revenue. The Netherlands, Ireland and Australia look large among exports but rest on only 3–9 customers each (one Dutch customer is 98% of the Netherlands' revenue); Germany and France, with about 90 customers each, look steadier.
6. **Orders arrive midday.** About 78% of orders are placed between 10:00 and 15:59. Thursday is busiest and Sunday quietest (with smaller orders). No transactions are recorded on Saturdays.
7. **Cancellations are small but frequent.** They are about 2% of product revenue by value, yet cancellation invoices equal about 17% of sales invoices in number.

## Tools and technologies

- **Python 3.12** with **pandas** and **numpy** for cleaning, and **matplotlib** / **seaborn** for exploratory charts.
- **Jupyter notebooks** (run in Jupyter or VS Code) for the cleaning and analysis stages.
- **Power BI Desktop** for the report and semantic model.
- **Power Query (M)** for parameterised data loading, **DAX** for the measures, and **PBIP/TMDL** for version-controllable model files.
- **Git / GitHub** for version control.

## Repository structure

```
.
├── data/
│   ├── raw/          # put Online Retail.xlsx here (not tracked by git)
│   └── processed/    # cleaned CSVs are written here (not tracked by git)
├── notebooks/
│   ├── data_cleaning.ipynb      # Stage 1: raw data to clean sales and returns
│   ├── eda_notebook.ipynb       # Stage 2: audit, analysis, executive summary
│   └── returns_notebook.ipynb   # early look at returns (kept for reference)
├── power-bi/
│   ├── online retail.pbip           # Power BI Project entry point
│   ├── online retail.Report/        # report pages and visuals
│   └── online retail.SemanticModel/ # star-schema model, measures, M queries
├── .gitignore
├── LICENSE
├── requirements.txt
└── README.md
```

## Reproduce it yourself

### 1. Rebuild the cleaned data

```bash
pip install -r requirements.txt
```

1. Download `Online Retail.xlsx` from the [UCI page](https://archive.ics.uci.edu/dataset/352/online+retail) and place it in `data/raw/`.
2. Run `notebooks/data_cleaning.ipynb` top to bottom. The cleaned CSVs appear in `data/processed/`.
3. Run `notebooks/eda_notebook.ipynb` (it reads those two CSVs, so the order matters).

Python 3.12 is required: the notebooks use f-strings with nested quotes. If a notebook misbehaves partway through, use **Restart** then **Run All**, because some cells mutate tables in place.

### 2. Refresh the Power BI model

1. Open `power-bi/online retail.pbip` in Power BI Desktop.
2. In **Transform data** → **Manage parameters**, set `pProjectRoot` to the folder where you cloned the repository (for example `C:\repos\online-retail-data-cleaning`), with **no trailing slash**. The committed default is `F:\projects\04_online-retail-data-cleaning`.
3. Click **Refresh**. Both CSV files are imported and the measures recalculate.
4. Save the PBIP file if you want the new path persisted locally.

## Limitations and assumptions

These do not break the analysis, but they matter before quoting a number.

**About the data**

- **One year, one retailer.** The autumn peak could be seasonal or a one-off; the data cannot say. December 2011 covers only nine days.
- **About 15% of revenue has no customer ID.** Customer analysis therefore covers identified customers only. These rows are not confirmed guest checkouts.
- **"New customer" means "first seen in this data".** Early-2011 new-customer counts are inflated, so the September–October rise is the more trustworthy part.
- **No Saturday transactions, and an undocumented time zone.** Hourly patterns are the recorded times (likely UK time, unconfirmed).

**About the decisions**

- **Duplicates and the three bulk orders are removed or excluded on assumption.** The three orders look like data-entry corrections (each was cancelled within minutes); the product-scope sensitivity is 4.6442% versus the 2.3111% headline.
- **Sixteen very large cancellation lines are flagged but kept.** They carry £31,518.21 (13.7% of cancelled value) and 27,960 units (24.4%); excluding them gives 1.9948%.
- **Cancellations are not matched to their original orders.** So the cancellation figures are invoice-based ratios, not the share of orders cancelled.
- **The unit cancellation rate was corrected** from 2.1227% to 2.1237% after a join bug that dropped 16 return-only lines.
- **Product concentration is probably understated**, because colour variants have separate stock codes.

**About the conclusions**

- **Revenue is not profit.** Without cost data, "high-value" only means "high revenue".
- **Some export "markets" are really a few accounts** (3–9 customers each).
- **This is description, not explanation.** The project does not claim causation or include forecasting.

## What's next

Possible extensions: matching each cancellation to the order it cancelled (to measure cancellation per order), customer segmentation (for example RFM), and a second year of data to test whether the autumn peak is seasonal.

## Credits and license

> Dataset citation: Chen, D. (2015). *Online Retail* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33

The dataset is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See the `LICENSE` file for the license of this repository's code.
