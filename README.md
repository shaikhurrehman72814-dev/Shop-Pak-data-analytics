# ShopPak: E-commerce Returns, Profit and Customer Analytics

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Dashboard-FF4B4B?logo=streamlit&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-Charts-3F4F75?logo=plotly&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-Analysis-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Forecasting-013243?logo=numpy&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-Dataset-217346?logo=microsoftexcel&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Chart.js-F7DF1E?logo=javascript&logoColor=black)

**An interactive analytics project for a fictional Daraz-style Pakistani online marketplace that receives plenty of orders but earns almost no profit.** It answers three questions a CEO would ask: *which products lose money, which cities and payment methods drive returns, and which customers are worth protecting.*

> **Data notice:** all data is **synthetic**. It was generated for this project, with return-rate patterns set deliberately (see [Dataset Overview](#dataset-overview)). The findings therefore demonstrate the analytical method; they are not statistics about the real Pakistani e-commerce market. Profit is an **estimate** built from stated assumptions.

## At a glance

| Metric (500 orders, Jan to Oct 2025) | Value |
|---|---|
| Delivered sales | PKR 2,194,402 |
| Return rate (returned / all orders) | 28.0% (140 orders) |
| Cancellation rate | 6.4% (32 orders) |
| Estimated net profit | PKR 41,102 (1.9% of delivered sales) |
| Estimated cost of returns | PKR 164,464, against PKR 286,207 gross margin |

**Navigation:** [Dashboards](#interactive-dashboards) · [Business problem](#business-problem) · [Dataset](#dataset-overview) · [Methodology](#technical-workflow-and-methodology) · [Findings](#key-findings) · [Recommendations](#business-recommendations) · [Run it](#how-to-run) · [Limitations](#limitations-and-future-improvements)

---

## Interactive Dashboards

### 🌐 Live Dashboard

**[Open ShopPak Interactive Dashboard](https://htmlpreview.github.io/?https://raw.githubusercontent.com/shaikhurrehman72814-dev/Shop-Pak-data-analytics/main/ShopPak%20Analytics%20Dashboard.html)**

The standalone HTML dashboard includes four interactive pages with cross-filtering and a Power BI-style layout. It loads Chart.js from a CDN, so an internet connection is required.

The source file is also available here: [ShopPak Analytics Dashboard.html](ShopPak%20Analytics%20Dashboard.html).

Both dashboard implementations are designed around the same 500-order dataset and documented profit assumptions.

## Business Problem

ShopPak is a fictional marketplace in the style of Daraz. Order volume is healthy, but profit is thin and **28% of orders come back**. Management cannot see:

1. which **products** lose money once returns and shipping are counted,
2. which **cities and payment methods** produce the most returns,
3. which **customers** generate the most value.

Without this view, the business cannot decide where to fix size guidance, restrict cash on delivery (COD), or focus retention spending.

## Project Objectives

- Quantify the return problem by category, city, payment method and price band.
- Translate returns into money: build a transparent per-order profit estimate and find loss-making products.
- Identify high-value (VIP) and repeat customers using Customer_ID only.
- Forecast the next three months and measure forecast accuracy with a back-test.
- Show a reproducible cleaning workflow and a privacy-by-design approach.
- Deliver the results as browser dashboards plus a Power BI implementation blueprint.

## Dataset Overview

**File:** [`ShopPak_Ecommerce_Data.xlsx`](ShopPak_Ecommerce_Data.xlsx) (Excel Tables `tblOrders`, `tblCustomers`; dropdown validation and conditional formatting on `Order_Status`).

| Sheet | Rows | Columns |
|---|---|---|
| **Orders** | 500 | `Order_ID`, `Order_Date`, `City`, `Product`, `Category`, `Price_PKR`, `Payment_Method`, `Order_Status`, `Customer_ID` |
| **Customers** | 200 | `Customer_ID`, `Gender`, `Age`, `City`, `Total_Orders`, `First_Year` |

Verified properties of the file:

- **Period:** 2025-01-01 to 2025-10-30. **Missing values:** 0. **Duplicate Order_IDs:** 0.
- **Catalogue:** 19 products in 6 categories (Mobile, Fashion, Grocery, Electronics, Home & Kitchen, Beauty); prices PKR 809 to 41,999.
- **Status:** 328 Delivered, 140 Returned, 32 Cancelled.
- **Payment mix:** COD 275 (55%), Card 125 (25%), Bank Transfer 50 (10%), Wallet 50 (10%).
- **Customers:** age 18 to 53, `First_Year` 2019 to 2025. `Total_Orders` is an Excel `COUNTIF` formula over the Orders sheet (range 1 to 8), so it always agrees with the order data.
- **No phone, address, email or name fields exist.**

**How the data was made (important):** orders were simulated so that Fashion returns are about 35%, Karachi about 22%, overall about 28%, and COD returns exceed Card returns. These patterns are **built in by design** to give the analysis clear signals. The generator script is not part of this repository (see [Limitations](#limitations-and-future-improvements)).

## Tools and Technologies

| Area | Used |
|---|---|
| Language and data | Python, pandas, NumPy |
| Dashboard (app) | Streamlit, Plotly (`plotly.graph_objects`), custom CSS |
| Dashboard (standalone) | HTML, CSS, JavaScript, Chart.js 4.4.1, chartjs-plugin-datalabels 2.2.0 (CDN) |
| Data file | Excel (`.xlsx`) built with openpyxl: tables, formulas, validation, conditional formatting |
| Standard library | `difflib` (fuzzy city matching), `inspect`, `pathlib` |
| Documentation | Markdown; Power BI blueprint with DAX and Power Query M (documentation only, see below) |

## Technical Workflow and Methodology

1. **Load:** `pd.read_excel` on both sheets (cached with `st.cache_data`); dates parsed, a `Month` field derived.
2. **Profit model:** the file contains prices but no costs, so a per-order profit is **estimated** with explicit assumptions (below). Constants sit at the top of `app.py`.
3. **Filter:** sidebar City, Category and Payment filters apply to every analytical tab. Charts use unique keys so identical filtered charts do not clash.
4. **Aggregate and visualise:** grouped KPIs (returns, sales, profit) rendered with Plotly.
5. **Forecast and back-test**, **segment customers**, and **enforce privacy** (sections below).

**KPI definitions:** *Return %* = Returned orders ÷ all orders in the group. *Sales* = Delivered orders only. *Profit* = estimate below.

| Estimated profit rule | Assumption |
|---|---|
| Delivered | Price × category margin, minus PKR 180 shipping, minus 2% COD cash-handling fee on COD |
| Returned | Minus PKR 180 outbound and PKR 220 return shipping, minus 25% of price lost (Fashion, Beauty) or 5% (others), minus PKR 100 for a failed COD |
| Cancelled | Minus PKR 50 processing |
| Margins | Mobile 5%, Fashion 30%, Grocery 6%, Electronics 18%, Home & Kitchen 25%, Beauty 38% |

These figures are assumptions chosen for the scenario, not observed business data. Change them in `app.py` to test other cases.

## Data Cleaning and Preparation

The Excel dataset is already clean (0 nulls, 0 duplicates). To demonstrate the cleaning workflow, the **Data Cleaning** tab builds 10 deliberately dirty rows from real orders and cleans them with `clean_orders()`:

| Defect injected | Count | Fix |
|---|---|---|
| Duplicate order (same `Order_ID`) | 2 | `drop_duplicates` on `Order_ID`, keeping the first row |
| Missing price | 3 | Filled with the median price of the same product |
| Wrong city spelling (`karachi `, `Lahor`, `Pindi`) | 3 | Trim and title-case, alias dictionary, then `difflib` fuzzy match (cutoff 0.7) |

The tab shows the before and after tables and the function source. The defects are simulated; this is a demonstration of method, not cleaning of a genuinely messy source.

## Analysis and Implementation

- **Returns:** rate by category, city, payment method and price band; City × Category heatmap (cells under 5 orders are hidden in the HTML version).
- **Profit:** profit by product, profit per order by payment method, and a **profit waterfall** from gross margin to net profit.
- **Funnel and growth:** orders placed, not cancelled, delivered; month-over-month order growth.
- **Concentration:** Pareto (80/20) of delivered sales by product; sales treemap.
- **Customers:** VIP ranking by delivered sales; repeat rate (customers with 2+ orders); rule-based **RFM segments** (Champions, Loyal, Regular, At Risk, One-time), with the rules shown in the app.
- **Forecast:** three methods compared on orders, delivered sales and profit: linear trend (NumPy `polyfit`), Holt linear exponential smoothing (α and β chosen by grid search on squared error), and a 3-month moving average. **Back-test:** train on the first 7 months, predict the last 3, compare mean absolute error (MAE). The shaded range is one standard deviation of the linear-trend residuals.
- **Governance:** only `Customer_ID` is displayed. A `safe()` function drops any column named phone, address, email, name or CNIC before a table is shown, and the Governance tab includes a column audit.

## Dashboard Features and Visualizations

| Streamlit tab | What it answers |
|---|---|
| Executive Overview | KPI cards (orders, delivered sales, return %, cancel %, profit, margin); monthly sales line |
| Return Problem | Return % by category (Fashion in red), city, payment method; most-returned products |
| City & Sales | Delivered sales by city (Karachi red, Faisalabad green); selected-city view; comparison table |
| Customer & Profit | Top 10 VIP customers, COD vs Card profit, repeat rate; profit assumptions |
| Data Cleaning | Before and after on 10 dirty rows, with the cleaning code |
| Forecast | Three-method forecast with back-test accuracy table |
| AI Governance | Privacy principles and column audit |
| Analyst Charts | Loss-making products, waterfall, funnel, Pareto, heatmap, bubble chart, box plot, treemap, RFM |

The standalone HTML dashboard has four pages (Executive Overview, Return Problem, City & Sales, Customer & Profit). Clicking a bar applies that value as a filter.

<!-- Screenshots are not included yet. Add images under docs/screenshots/ and embed them here. -->

## Key Findings

All numbers below come from `ShopPak_Ecommerce_Data.xlsx`. Because the data is synthetic and partly engineered, read them as a demonstration of the analysis. Profit figures depend on the assumptions above.

**1. Returns cost far more than they appear to.** Estimated return losses (return shipping, written-off goods, failed COD) total PKR 164,464, against PKR 286,207 of gross margin on delivered orders. Net profit is PKR 41,102, or 1.9% of delivered sales.

| Waterfall item (estimated, PKR) | Amount |
|---|---|
| Gross margin on delivered orders | +286,207 |
| Outbound shipping | −59,040 |
| COD cash-handling fee | −20,000 |
| Return shipping (both ways) | −56,000 |
| Written-off goods on returns | −98,564 |
| Failed COD extra cost | −9,900 |
| Cancelled orders | −1,600 |
| **Net profit** | **+41,102** |

**2. Fashion has the highest return rate; Grocery has the lowest but loses money.** Fashion returns are 34.5% (142 orders) versus 14.7% for Grocery. Fashion paid via COD returns 42.2% versus 25.0% via Card. Yet under the margin assumptions Fashion is still profitable overall (+PKR 12,886), while thin-margin Grocery is a net loss (−PKR 14,439) because flat shipping outweighs its margin.

**3. COD loses money; prepaid methods make it.** COD return rate is 36.0% versus 16.0% for Card. Estimated profit per order: COD −PKR 120 (275 orders), Card +PKR 312 (125), Bank Transfer +PKR 310 (50), Wallet +PKR 393 (50).

**4. Seven of 19 products are loss-making (estimated):** Khussa (−6,448), Basmati Rice 5kg (−5,628), Atta 10kg (−4,906), Kurti (−4,349), Cooking Oil 5L (−3,905), Tecno Spark 20 (−1,028), Face Wash (−558). The top earners are Sneakers (+16,229), Smart Watch (+10,565) and Electric Kettle (+10,005).

**5. City pattern.** Karachi has the lowest return rate (22.2%, 144 orders) and the most orders. Peshawar (47.1%, 34 orders) and Multan (40.0%, 30 orders) are highest, but these samples are small. Lahore leads delivered sales (PKR 596,624) ahead of Karachi (PKR 568,975).

**6. Customers.** The top 10 customers account for 31.9% of delivered sales; the largest is CUST-140 (PKR 104,195). 64.0% of the 200 customers placed two or more orders.

**7. Forecast.** On monthly orders, Holt smoothing had the lowest back-test error (MAE 7.4, versus 9.0 for linear trend and 16.7 for the moving average) and projects about 66, 70 and 73 orders for Nov 2025 to Jan 2026. With only 10 monthly points, seasonality (for example Ramadan or Eid) cannot be estimated.

## Business Recommendations

These are suggestions drawn from the findings above; none has been tested.

1. **Reduce Fashion returns:** add size charts and fit guidance, and offer exchanges instead of refunds. Track the Fashion return rate before and after.
2. **Manage COD risk:** confirm COD orders by call or message, and test a small prepaid discount (for example on Card or Wallet). Review COD limits in high-return cities once larger samples confirm the pattern.
3. **Fix thin-margin products:** for Grocery and the loss-making items, test minimum basket values, bundles or a shipping fee.
4. **Protect high-value customers:** build retention offers for the top-spending and repeat customers (RFM Champions and Loyal).
5. **Collect real cost data:** replace the profit assumptions with actual product cost, shipping and return handling cost before acting on product-level conclusions.

## Project Structure

```
ShopPak/
├── app.py                          # Streamlit dashboard (analysis, charts, forecast, cleaning demo)
├── ShopPak_Ecommerce_Data.xlsx     # Dataset: Orders (500 rows) and Customers (200 rows)
├── ShopPak Analytics Dashboard.html  # Standalone browser dashboard (Chart.js, data embedded)
├── POWERBI_GUIDE.md                # Power BI blueprint: Power Query M, data model, DAX, page layouts
├── ShopPak_PowerBI_Theme.json      # Power BI theme (orange and black)
├── PRESENTATION.md                 # 5-minute presentation script
├── requirements.txt                # Python dependencies
├── README.md
└── .streamlit/
    └── config.toml                 # Streamlit theme (optional)
```

Note on Power BI: [`POWERBI_GUIDE.md`](POWERBI_GUIDE.md) is a step-by-step design document with DAX and Power Query code. No `.pbix` file is included, and the DAX has not been executed in Power BI Desktop in this repository.

## How to Run

Requires Python 3.9 or newer.

```bash
# 1. Get the project and open its folder
git clone <your-repository-url>
cd ShopPak

# 2. Install dependencies
pip install -r requirements.txt

# 3. Start the dashboard (opens in your browser at http://localhost:8501)
streamlit run app.py
```

- Keep `ShopPak_Ecommerce_Data.xlsx` in the same folder as `app.py`.
- If the `streamlit` command is not found, use `python -m streamlit run app.py`.
- Stop the app with `Ctrl + C` in the terminal.

## Limitations and Future Improvements

**Limitations**

- **Synthetic data with engineered patterns.** Findings show method, not market truth.
- **Profit is an assumption-based estimate**; the dataset has no product cost, shipping or return-handling data.
- **Small subgroups.** Several cities have 30 to 51 orders, so city differences (especially Peshawar and Multan) are indicative only.
- **Short history.** Ten months allow no seasonality in the forecast.
- **Duplicated logic.** The Streamlit app and the HTML dashboard each implement the profit rules separately; there are no automated tests.
- **Reproducibility gap.** The script that generated the dataset is not in this repository.
- **Power BI part is a blueprint**, not a built report.
- **Language.** Insight text inside the dashboards mixes Roman Urdu and English.

**Future improvements**

- Add the data-generation script with a fixed random seed, and unit tests for the profit and forecast functions.
- Replace assumptions with real cost data, or test on a public e-commerce dataset.
- Host the HTML dashboard (for example on GitHub Pages) and add screenshots.
- Build the Power BI report from the blueprint and add the `.pbix`.
- Add statistical tests (for example, a chi-square test on return rates) and seasonality once 12 or more months are available.
- Translate dashboard annotations to English.

## Skills Demonstrated

- **Analysis:** KPI design, exploratory analysis, segmentation (RFM), Pareto analysis, profit modelling with explicit assumptions.
- **Forecasting:** method comparison with a back-test and honest uncertainty.
- **Python:** pandas, NumPy, Plotly, Streamlit, defensive coding (empty filters, privacy guard).
- **Data preparation:** deduplication, imputation and fuzzy-matching workflow; Excel tables, formulas and validation.
- **Visualisation and UX:** interactive filtering, brand-consistent design, a standalone JavaScript dashboard.
- **Business communication:** problem framing, findings separated from recommendations, a presentation script, and documented limitations.
- **BI tooling knowledge:** Power BI data model, DAX and Power Query design (documented, not executed).

---

## Author

**Abdul Rehman Shaikh**  
**DATA ANALYST**  
GitHub: [shaikhurrehman72814-dev](https://github.com/shaikhurrehman72814-dev)
