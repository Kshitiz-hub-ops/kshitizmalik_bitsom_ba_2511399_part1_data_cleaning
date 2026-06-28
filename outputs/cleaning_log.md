# Data Cleaning Log
**Project:** Business Data Cleaning, Validation & Excel Reporting  
**Analyst:** Kshitiz Malik | ID: ba_2511399  
**Dataset:** raw_orders.xlsx  
**Log Date:** 28 June 2026

---

## 1. Issues Identified in Raw Dataset

| Issue Category | Detail | Count |
|---|---|---|
| Mixed date formats | order_date and ship_date use at least 7 different formats (DD MMM YYYY, MM/DD/YYYY, DD-MM-YYYY, YYYY-MM-DD, etc.) | All rows |
| Extra whitespace | Leading/trailing/multiple spaces in region, segment, ship_mode, payment_status | Multiple rows |
| Case inconsistencies | Values like "NORTH", "STANDARD CLASS", "FIRST CLASS", "storage" present | Multiple rows |
| Missing region | Region field blank or whitespace only | 25 rows |
| Missing ship_mode | Ship mode field blank | 21 rows |
| Missing discount | Discount cell empty | 18 rows |
| Negative discount | Discount values below zero | 15 rows |
| High discount (>90%) | Unusual discount values above 0.9 | 0 rows |
| Missing order_date | Blank order date | 0 rows |
| Missing ship_date | Blank ship date | 0 rows |
| Invalid order_date | Value present but unrecognizable as date | 0 rows |
| Invalid ship_date | Value present but unrecognizable as date | 0 rows |
| Ship before order | ship_date earlier than order_date | 22 rows |
| Impossible calendar date | e.g., Feb 29 in a non-leap year | 0 rows |
| Exact duplicate rows | Fully identical rows | 20 rows |
| Conflicting duplicate order IDs | Same order_id with differing data | 12 IDs |
| Sales calculation mismatch | calculated_sales differs from reported sales by >₹1 | 41 rows |
| Profit calculation mismatch | calculated_profit differs from reported profit by >₹1 | 41 rows |

---

## 2. Cleaning Actions Performed

### 2.1 Text Standardisation
- Applied `.strip()` and collapsed internal whitespace using regex on all text fields.
- Converted customer_name, segment, region, state, city, category, sub_category, ship_mode, payment_status, order_status to Title Case.
- Resolved case variants: "NORTH" → "North", "STANDARD CLASS" → "Standard Class", "FIRST CLASS" → "First Class", "storage" → "Storage", "Corporate " → "Corporate".
- Normalised payment_status trailing spaces (e.g., "Paid " → "Paid").

### 2.2 Date Parsing
- Built a multi-format parser covering all observed patterns:
  `DD MMM YYYY`, `YYYY-MM-DD`, `MM/DD/YYYY`, `DD-MM-YYYY`, `DD/MM/YYYY`, `M/D/YYYY`, `DD MMM YYYY`.
- Stored parsed dates in `order_date` and `ship_date` columns with DD-MMM-YYYY Excel format.
- Records where parsing returned NaT are flagged Invalid.

### 2.3 Duplicate Handling
- Removed **20 exact duplicate rows** (all column values identical).
- Retained both copies of conflicting duplicate order IDs but assigned "Warning" flag to both.
- Conflicting IDs logged in data_quality_report.xlsx → Duplicate Summary sheet.

### 2.4 Business Rule Application
- **Missing region:** Filled with literal string "Unknown"; flagged Warning.
- **Missing ship_mode:** Filled with literal string "Unknown"; flagged Warning.
- **Missing discount:** Set `cleaned_discount = 0.0` where all numeric fields (quantity, unit_price, cost) are valid; flagged Warning.
- **Negative discount:** `cleaned_discount` set to NaN; record flagged Invalid.
- **Discount > 0.9:** `cleaned_discount` set to NaN; record flagged Invalid.
- **Cancelled / Failed payment / Returned / Refunded orders:** Excluded from all pivot summaries that represent completed sales. Separately counted in Non-Completed by Region pivot sheet.
- **Ship date before order date:** `shipping_delay_days` calculated as negative; record flagged Invalid.

### 2.5 Calculated Columns Added

| Column | Formula / Logic |
|---|---|
| `cleaned_discount` | Standardised discount; NaN for invalid values |
| `calculated_sales` | `quantity × unit_price × (1 − cleaned_discount)` |
| `calculated_profit` | `calculated_sales − cost` |
| `profit_margin` | `calculated_profit / calculated_sales` |
| `shipping_delay_days` | `ship_date − order_date` (days) |
| `order_month` | Month number extracted from order_date |
| `order_year` | Year extracted from order_date |
| `data_quality_flag` | "Clean" / "Warning" / "Invalid" based on rule violations |

---

## 3. Business Rules Applied

| Rule | Action |
|---|---|
| Missing region | Fill "Unknown", flag Warning |
| Missing ship_mode | Fill "Unknown", flag Warning |
| Missing discount (all numeric fields valid) | Set to 0, flag Warning |
| Negative discount | Set cleaned_discount = NaN, flag Invalid |
| Discount > 90% | Set cleaned_discount = NaN, flag Invalid |
| Ship date < order date | Flag Invalid; shipping_delay_days is negative |
| Impossible date (e.g., Feb 29 non-leap) | Flag Invalid |
| Cancelled / Failed / Refunded orders | Excluded from completed sales pivots |
| Exact duplicate rows | Removed |
| Conflicting duplicate order IDs | Both retained with Warning flag |

---

## 4. Assumptions Made

1. Where a discount field is blank AND all other numeric columns (quantity, unit_price, cost) are present and valid, a discount of 0 is assumed (no promotion applied).
2. Conflicting duplicate order IDs are treated as data entry errors; both rows are retained to avoid silently losing potentially valid records; the analyst team should manually review these.
3. The tolerance for a sales or profit "mismatch" is set at ₹1.00 to account for rounding differences between source systems.
4. Ship mode titles like "STANDARD CLASS" or "FIRST CLASS" are assumed to be the same as their Title Case counterparts due to system export inconsistencies.
5. The `calculated_sales` formula (quantity × unit_price × (1 − discount)) is the business-agreed formula; where this deviates from the reported `sales` column, `calculated_sales` is used as authoritative.
6. Only orders with order_status = "Completed" AND payment_status = "Paid" are counted in completed-sales pivot summaries.

---

## 5. Records Removed

| Action | Count |
|---|---|
| Exact duplicate rows removed | 20 |

No other records were hard-deleted. All flagged records are retained in cleaned_orders.xlsx with appropriate `data_quality_flag` labels.

---

## 6. Records Flagged

| Flag Level | Count |
|---|---|
| Clean | 764 |
| Warning | 113 |
| Invalid | 35 |
| **Total Cleaned** | **912** |

---

## 7. Limitations

- Date parsing is pattern-based; ambiguous formats (e.g., `03/04/2024` could be March 4 or April 3) are resolved by trying the most common format first (MM/DD/YYYY). This could misclassify a small number of dates.
- The profit margin formula uses calculated_sales as the denominator; rows where cleaned_discount is NaN produce a NaN margin and are not included in aggregate margin calculations.
- Conflicting duplicate order IDs require manual business review to determine the authoritative record; this log cannot resolve the conflict automatically.
- The dataset does not include a returns/refunds amount column, so refunded order financials cannot be netted out — they are excluded from sales totals entirely.
