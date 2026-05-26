# Superstore Sales Performance Analysis
**Alfido Tech Internship — Task 2**

---

## Overview

This project analyses the Superstore Sales dataset (sourced from Kaggle) to uncover revenue trends, regional performance gaps, category leaders, and seasonal patterns. It fulfils all requirements for Alfido Tech Internship Task 2.

---

## Dataset

| Attribute | Detail |
|---|---|
| Source | [Kaggle — Superstore Sales by bhanupratapbiswas](https://www.kaggle.com/datasets/bhanupratapbiswas/superstore-sales) |
| File | `superstore_final_dataset__1_.xlsx` |
| Shape | 9,800 rows × 18 columns |
| Date Range | 2015-01-03 to 2018-12-30 |
| Missing Values | 11 (Postal Code only — 99.9% complete) |

### Columns

| Column | Type | Description |
|---|---|---|
| Row_ID | int64 | Unique row identifier |
| Order_ID | object | Order reference number |
| Order_Date | datetime64 | Date order was placed |
| Ship_Date | datetime64 | Date order was shipped |
| Ship_Mode | object | Shipping method (Standard, First Class, etc.) |
| Customer_ID / Name | object | Customer identifier and name |
| Segment | object | Consumer / Corporate / Home Office |
| Country / City / State | object | Geographic fields |
| Postal_Code | float64 | Postal code (11 missing values) |
| Region | object | West / East / Central / South |
| Product_ID / Name | object | Product identifier and name |
| Category | object | Technology / Furniture / Office Supplies |
| Sub_Category | object | 17 sub-categories (Phones, Chairs, etc.) |
| Sales | float64 | Sale amount in USD |

---

## Project Structure

```
superstore-analysis/
│
├── superstore_final_dataset__1_.xlsx   # Raw dataset
│
├── superstore_analysis.ipynb           # Jupyter Notebook (analysis + charts)
├── superstore_report.pdf               # PDF summary report
│
└── README.md                           # This file
```

---

## Deliverables

### 1. `superstore_analysis.ipynb` — Jupyter Notebook
A fully runnable notebook containing:
- Data loading and inspection (`info()`, `describe()`, `head()`)
- Missing value analysis
- Summary statistics — mean, median, mode, std deviation, min/max, percentiles
- Data type documentation
- **6 visualizations:**
  - Bar Chart — Sales by Category
  - Bar Chart — Sales by Region
  - Line Chart — Quarterly Revenue Trend (2015–2018)
  - Pie/Donut Chart — Revenue by Customer Segment
  - Histogram — Sales Distribution
  - Horizontal Bar — Top 10 Sub-Categories by Sales
- KPI summary (Total Revenue, Orders, AOV, Q4 Share)
- Written insights as markdown cells

### 2. `superstore_report.pdf` — PDF Summary Report
A polished, styled report containing:
- KPI header cards
- Dataset overview and data types table
- Summary statistics table
- 4 embedded charts
- Category and regional breakdown tables
- Top 5 sub-categories table
- 3 actionable insights in callout boxes

---

## Key Findings

| Metric | Value |
|---|---|
| Total Revenue | USD 2,261,537 |
| Unique Orders | 4,922 |
| Average Order Value | USD 459 |
| Q4 Revenue Share | ~35% |
| Sales Mean | USD 230.77 |
| Sales Median | USD 54.49 |
| Sales Mode | USD 12.96 |
| Top Category | Technology (USD 827K, 32%) |
| Top Region | West (USD 710K, 27%) |
| Weakest Region | South (USD 389K, 15%) |

---

## 3 Actionable Insights for Alfido Tech

**1. Double Down on Technology Products**
Technology leads all categories at USD 827K (32% share). Prioritise high-ticket tech stock, curated bundles, and warranty upsells to grow average order value.

**2. Invest in the South Region**
The South generates only USD 389K (15%) vs the West's USD 710K (27%). A targeted regional campaign focusing on metros like Houston, Atlanta, and Miami can close this gap.

**3. Capitalise on Q4 Seasonality**
Q4 accounts for ~35% of annual sales. Plan inventory 6–8 weeks ahead, launch pre-holiday promotions in September, and use Q1–Q2 loyalty incentives to smooth the revenue dip.

---

## How to Run the Notebook

### Requirements
```bash
pip install pandas matplotlib numpy openpyxl
```

### Steps
1. Place `superstore_final_dataset__1_.xlsx` in the same directory as the notebook (or update the file path inside the notebook).
2. Open `superstore_analysis.ipynb` in Jupyter Lab or Jupyter Notebook.
3. Run all cells — `Kernel > Restart & Run All`.

> **Note:** The notebook file path is currently set to `/mnt/user-data/uploads/superstore_final_dataset__1_.xlsx`. Update this to your local path before running.

---

## Tools Used

| Tool | Purpose |
|---|---|
| Python 3.12 | Core language |
| pandas | Data loading, cleaning, analysis |
| matplotlib | All visualizations |
| numpy | Numerical operations |
| reportlab | PDF generation |
| nbformat | Notebook creation |

---

## Author

Prepared for **Alfido Tech Internship — Task 2: Sales Performance Analysis**  
Dataset: Superstore Sales — Kaggle
