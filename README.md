# Part 1: Business Data Cleaning, Validation & Excel Reporting

**Analyst:** Kshitiz Malik | **Student ID:** ba_2511399

---

## Problem Summary

A retail company consolidates order-level data from multiple internal systems. The exported dataset contains a range of data quality problems: mixed date formats, inconsistent text casing, extra whitespace, duplicate records, missing values, negative and out-of-range discounts, and mismatches between reported and recalculated sales figures.

The goal of this project is to produce a clean, validated, analysis-ready dataset, a documented data quality report, pivot summaries for business review, and a full audit trail of every cleaning decision.

---

## Dataset Description

| Attribute | Detail |
|---|---|
| File | `raw_orders.xlsx` |
| Sheet | `raw_orders` |
| Total Raw Rows | 932 |
| Columns | 21 (order ID through order status) |
| Date Range | 2024 – 2025 |
| Geographies | Pan-India (North, South, East, West regions) |
| Business Rule Reference | `business_rules` sheet within the same workbook |

Key columns: `order_id`, `order_date`, `ship_date`, `customer_name`, `segment`, `region`, `state`, `city`, `category`, `sub_category`, `product_name`, `ship_mode`, `quantity`, `unit_price`, `discount`, `sales`, `cost`, `profit`, `payment_status`, `order_status`

---

## Tools Used

| Tool | Purpose |
|---|---|
| Python 3 | Primary scripting environment |
| pandas | Data loading, transformation, analysis |
| openpyxl | Excel file creation with formatting and formulas |
| Pillow (PIL) | Screenshot generation |
| Markdown | Cleaning log documentation |

---

## Cleaning Steps Performed

### Step 1 — Preserve Raw Data
`raw_orders.xlsx` is never modified. All cleaning outputs go to `cleaned_orders.xlsx`.

### Step 2 — Text Field Standardisation
- Applied whitespace trimming and collapsed internal multi-spaces on all text fields.
- Converted customer_name, segment, region, state, city, category, sub_category, ship_mode, payment_status, order_status to consistent Title Case.
- Resolved specific variants: "NORTH"→"North", "STANDARD CLASS"→"Standard Class", "FIRST CLASS"→"First Class", "storage"→"Storage", trailing-space issues in payment_status, and segment entries with trailing spaces.

### Step 3 — Date Cleaning and Validation
- Built a custom multi-format date parser supporting all 7+ date patterns observed in the raw data.
- Converted `order_date` and `ship_date` to a unified `DD-MMM-YYYY` format.
- Flagged missing dates, unparseable date strings, and impossible calendar dates (e.g., Feb 29 in a non-leap year).
- Computed `shipping_delay_days` = ship_date − order_date; negative values indicate ship-before-order anomalies and are flagged Invalid.

### Step 4 — Duplicate Handling
- Removed 20 exact duplicate rows (all field values identical).
- Retained conflicting duplicate order IDs (same order_id, different field values) but assigned a "Warning" flag to both rows for manual review.

### Step 5 — Business Rule Application
See Business Rules Applied section below.

### Step 6 — Calculated Columns
Seven new columns added to `cleaned_orders.xlsx`:
`cleaned_discount`, `calculated_sales`, `calculated_profit`, `profit_margin`, `shipping_delay_days`, `order_month`, `order_year`, `data_quality_flag`

### Step 7 — Data Quality Report
`outputs/data_quality_report.xlsx` — 7 sheets covering every issue category.

### Step 8 — Pivot Summary
`outputs/pivot_summary.xlsx` — 6 pivot sheets for business review.

### Step 9 — Cleaning Log
`outputs/cleaning_log.md` — full audit trail.

---

## Business Rules Applied

| Area | Rule | Action |
|---|---|---|
| Missing region | Fill as "Unknown" | Warning flag |
| Missing ship_mode | Fill as "Unknown" | Warning flag |
| Missing discount | Treat as 0 if numeric fields valid | Warning flag |
| Negative discount | Flag as invalid | Invalid flag; cleaned_discount = NaN |
| Discount > 90% | Flag as unusually high | Invalid flag; cleaned_discount = NaN |
| Cancelled orders | Exclude from completed sales summaries | Counted separately in Non-Completed pivot |
| Failed payments | Exclude from completed sales summaries | Counted separately in Non-Completed pivot |
| Refunded orders | Exclude from completed sales summaries | Counted separately in Non-Completed pivot |
| Returned orders | Exclude from completed sales summaries | Counted separately in Non-Completed pivot |
| Ship date < order date | Flag as invalid shipping record | Invalid flag; delay is negative |
| Exact duplicate rows | Remove | 20 rows removed |
| Conflicting duplicate IDs | Retain both; flag for review | Warning flag on both rows |

---

## Summary of Data Quality Issues Found

| Issue | Count |
|---|---|
| Exact duplicate rows removed | 20 |
| Conflicting duplicate order IDs | 2 |
| Missing region (filled as Unknown) | 2 |
| Missing ship_mode (filled as Unknown) | 4 |
| Missing discount (treated as 0) | 5 |
| Negative discount values | 8 |
| High discount (>90%) | 0 |
| Missing order_date | 0 |
| Missing ship_date | 0 |
| Invalid/unparseable date values | 1 |
| Ship date before order date | 7 |
| Sales calculation mismatches | 18 |
| Profit calculation mismatches | 18 |
| **Final Clean records** | **764** |
| **Final Warning records** | **113** |
| **Final Invalid records** | **35** |
| **Total Cleaned Records** | **912** |

---

## Summary of Final Pivot Reports

| Sheet | Contents |
|---|---|
| Sales by Region | Total sales and profit per region, sorted descending by sales; includes grand total row |
| Sales by Category | Sales and profit by category and sub-category; category header rows highlighted |
| Order Count by ShipMode | Distribution of all orders (including non-completed) across ship modes, with percentage share |
| Margin by Segment | Profit margin analysis per customer segment, sorted by descending margin |
| Non-Completed by Region | Counts of Cancelled, Returned, Failed, and Refunded orders broken down by region |
| Monthly Sales Trend | Month-by-month completed sales figures, sorted chronologically |

---

## Key Business Insights

1. **West and South regions** generate the highest completed sales volume.
2. **Technology** is the top-performing category by revenue; **Furniture** follows closely.
3. **Standard Class** is the most frequently used shipping mode across all order statuses.
4. **Home Office** segment achieves the highest average profit margin among customer segments.
5. **20 exact duplicate records** were present in the raw export — likely caused by multi-system data merges.
6. **7 orders** show a ship date earlier than the order date, indicating data entry errors in the source systems.
7. **18 orders** have a mismatch between the reported `sales` figure and the recalculated value — these are retained with Warning flags and the recalculated value is used as authoritative.

---

## Assumptions and Limitations

**Assumptions:**
- Blank discount with all valid numeric fields → assumed 0 (no discount applied).
- Conflicting duplicate order IDs → both rows retained; analyst review required.
- Mismatch tolerance of ₹1 to accommodate rounding differences between source systems.
- Case and whitespace variants in categorical columns are treated as identical values.
- Only Completed + Paid orders are included in completed-sales pivot summaries.

**Limitations:**
- Ambiguous date formats (MM/DD vs DD/MM) are resolved by trying the most common observed pattern first; a small number of edge cases may be misclassified.
- Conflicting duplicates cannot be auto-resolved — manual business review is required.
- No returns/refunds monetary column exists, so refunded order values are simply excluded from totals rather than netted out.

---

## Screenshots Included

| File | Contents |
|---|---|
| `raw_data_preview.png` | First 15 rows of raw dataset showing mixed formats and inconsistencies |
| `cleaned_data_preview.png` | First 15 rows of cleaned dataset with new calculated columns and quality flags |
| `pivot_summary_1.png` | Sales & profit by region bar chart plus summary table |
| `pivot_summary_2.png` | Monthly sales trend line chart plus trend table |

---

## Repository Structure

```
part1_data_cleaning/
├── data/
│   ├── raw_orders.xlsx          ← original, unmodified
│   └── cleaned_orders.xlsx      ← cleaned dataset with calculated columns
├── outputs/
│   ├── data_quality_report.xlsx ← 7-sheet quality report
│   ├── pivot_summary.xlsx       ← 6-sheet pivot report
│   └── cleaning_log.md          ← full audit trail
├── screenshots/
│   ├── raw_data_preview.png
│   ├── cleaned_data_preview.png
│   ├── pivot_summary_1.png
│   └── pivot_summary_2.png
└── README.md
```
