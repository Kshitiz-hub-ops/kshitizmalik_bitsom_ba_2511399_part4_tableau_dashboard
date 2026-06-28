# Retail Executive Dashboard — Tableau Business Intelligence Project

**Analyst:** Kshitiz Malik  
**Scope:** Part 4 — Tableau Executive Dashboard and Data Storytelling  
**Data Window:** January 2024 through December 2025  
**Tool:** Tableau Desktop 2026.2

---

## Business Problem Summary

A retail organisation operating across four geographic regions in India requires a centrally accessible performance monitoring system for its leadership team. The business spans three product categories (Furniture, Office Supplies, Technology) and three customer segments (Consumer, Corporate, Home Office), with order volumes reaching 4,200 transactions over the two-year analysis window.

Leadership requires answers to five core business questions:

1. Is revenue growing or declining, and where are the seasonal peaks?
2. Which regions and states are driving or dragging performance?
3. Which product categories and sub-categories generate the most profit?
4. Is discounting policy aligned with profitability outcomes?
5. Where are operational risks concentrated — in shipping, returns, or customer segments?

This dashboard is designed to answer all five questions through a single, connected visual interface.

---

## Dataset Description

**File:** `data/dashboard_sales_data.xlsx`  
**Rows:** 4,200 orders  
**Time Period:** 2024-01-01 to 2025-12-31

| Column | Type | Description |
|---|---|---|
| order_id | String | Unique order identifier |
| order_date | Date | Date the order was placed |
| ship_date | Date | Date the order was dispatched |
| customer_id | String | Anonymised customer identifier |
| customer_segment | String | Consumer / Corporate / Home Office |
| region | String | North / South / East / West |
| state | String | Indian state name |
| city | String | City of delivery |
| category | String | Furniture / Office Supplies / Technology |
| sub_category | String | 13 sub-categories (Chairs, Copiers, Phones, etc.) |
| product_name | String | Specific product label |
| ship_mode | String | Same Day / First Class / Second Class / Standard Class |
| sales | Decimal | Order revenue in INR |
| quantity | Integer | Units ordered |
| discount | Decimal | Fractional discount applied (0.0 to 0.35) |
| profit | Decimal | Order profit in INR (can be negative) |
| return_flag | Integer | 1 if order was returned, 0 otherwise |
| delivery_days | Integer | Calendar days from order to delivery |
| customer_rating | Decimal | Post-purchase satisfaction rating (1.0 to 5.0) |
| campaign_channel | String | Organic / Social / Referral / Paid / Email / null |

**Key Metrics at Dataset Level:**  
- Total Sales: ₹21,70,17,651  
- Total Profit: ₹3,33,06,312  
- Overall Profit Margin: 15.3%  
- Return Rate: 4.55%  
- Average Delivery Days: 3.59  

---

## Tableau Workbook Description

**File:** `tableau/executive_dashboard.twbx`  
**Tableau Version:** 2026.2 (build 20262.26.0603.1643)  
**Format:** Packaged Workbook (includes embedded data source)

The workbook contains:  
- 8 individual analysis worksheets  
- 1 executive dashboard combining 5+ charts with interactive filters  
- 5 calculated fields defined in the datasource layer  

### Worksheets Included

| Sheet Name | Purpose | Chart Type |
|---|---|---|
| Monthly Sales Trend | Sales trajectory over 24 months | Line Chart |
| Regional Performance | Revenue and profit by region | Horizontal Bar Chart |
| Category Profitability | Profit by category and sub-category | Bar Chart |
| Customer Segment View | Sales and profit by segment | Bar Chart |
| Shipping Performance | Average delivery days by ship mode | Bar Chart |
| Discount vs Profit | Scatter relationship between discount and profit | Scatter Plot |
| Return Analysis | Return volume by category and segment | Bar Chart |
| Sub-Category Breakdown | Detailed sub-category profit ranking | Bar Chart |

---

## Calculated Fields Created

All five required calculated fields are defined directly in the Tableau datasource:

### 1. Profit Margin
```
[profit] / [sales]
```
Measures what percentage of each rupee of revenue becomes profit. Essential for comparing category efficiency.

### 2. Cost
```
[sales] - [profit]
```
Derives the implied cost of goods and operations from the available financial fields. Enables cost trend analysis without a separate cost column in the raw data.

### 3. Average Order Value
```
SUM([sales]) / COUNTD([order_id])
```
Tracks the average revenue per distinct order. Useful for understanding whether growth is driven by more orders or larger orders.

### 4. Return Rate
```
SUM([return_flag]) / COUNT([order_id])
```
Calculates the proportion of orders that were returned. Applied at category, segment, and region granularity to identify return risk concentration.

### 5. Shipping Delay Bucket
```
IF [delivery_days] = 0 THEN "Same Day"
ELSEIF [delivery_days] <= 2 THEN "Fast (1-2 Days)"
ELSEIF [delivery_days] <= 4 THEN "Standard (3-4 Days)"
ELSEIF [delivery_days] <= 6 THEN "Slow (5-6 Days)"
ELSE "Very Slow (7+ Days)"
END
```
Converts numeric delivery days into labelled operational bands for the shipping performance view. Makes the operational meaning of delivery speed immediately readable in filter and tooltip contexts.

---

## Dashboard Components

### KPI Cards (3 headline metrics at dashboard top)
- **Total Revenue** — SUM of all sales across the filtered period
- **Total Profit** — SUM of all profit, with colour encoding for positive/negative
- **Overall Return Rate** — Calculated Return Rate field expressed as a percentage

### Chart Panels (5+ interactive views on the main dashboard)
1. Monthly Sales Trend Line Chart (top left)
2. Regional Performance Bar Chart (top right)
3. Category Profitability Bar Chart (middle left)
4. Customer Segment Comparison (middle centre)
5. Shipping Performance Bar Chart (middle right)
6. Discount vs Profit Scatter Plot (bottom left)
7. Return Analysis Bar Chart (bottom right)

---

## Filters and Interactions

### Interactive Filters Available
1. **Region** — Filter all dashboard views to one or more geographic regions
2. **Category** — Narrow analysis to Furniture, Office Supplies, or Technology
3. **Customer Segment** — Focus on Consumer, Corporate, or Home Office behaviour
4. **Order Date Range** — Slice by month or year to compare periods
5. **Ship Mode** — Isolate fulfilment behaviour by shipping tier
6. **Campaign Channel** — Filter by acquisition source

### Dashboard Actions
- **Filter Action on Regional Bar Chart** — Clicking a region bar applies a cross-filter to all other views on the dashboard, enabling drill-through from region to category or segment detail without navigating away from the dashboard.

---

## Key Business Insights

1. Technology drives 84% of total profit on 71% of revenue — the highest margin category by a wide margin.
2. South region leads all zones in sales; East region is the significant underperformer.
3. Furniture's return rate (7.67%) is more than double that of any other category — a risk requiring urgent action.
4. Discounts above 30% consistently generate negative profit at the order level.
5. Home Office segment produces the highest total profit of any customer segment.
6. Standard Class shipping averages 4.71 delivery days — the longest of any mode and a customer satisfaction risk.
7. Tables and Bookcases sub-categories within Furniture are frequent sources of negative-profit orders.
8. Year-end quarters (Q3–Q4) consistently outperform first-half quarters across both years.

---

## Dashboard Story Summary

The business has two faces. The Technology category and Home Office segment represent a well-performing, margin-positive core. The Furniture category and East region represent structural underperformance driven by excess discounting, high return rates, and lower-value product mix.

The dashboard tells leadership where to protect (Technology, Home Office), where to fix (Furniture discounting, East region mix), and where to invest (First Class upgrade campaigns, loyalty programmes for top Home Office accounts).

Full narrative is available in `outputs/dashboard_story.md`.

---

## Assumptions and Limitations

- Date fields were imported as Excel serial date numbers and required Tableau date parsing. All date truncations use `MONTH()` and `YEAR()` functions.
- `return_flag` is treated as a binary integer (0 or 1). Return Rate is calculated as the SUM of return_flag divided by COUNT of orders, not as a ratio of unique customers.
- Approximately 5% of orders have null values in `campaign_channel`. These are excluded from channel-specific filters but included in all revenue and profit aggregations.
- Negative profit values are real — they represent loss-making orders, primarily in Furniture at high discount levels. These are not data errors.
- Geographic mapping uses the `state` field. Tableau's built-in India state geocoding is applied. A few city-level entries may require manual geocoding correction for precise map pins.
- The dataset does not include returns by reason code, making root-cause analysis of returns inferential rather than definitively evidenced.

---

## Screenshots Included

| File | Content |
|---|---|
| `screenshots/full_dashboard.png` | Complete executive dashboard with all 7 charts and KPI cards |
| `screenshots/sales_trend_view.png` | Monthly sales trend line chart — 24-month view |
| `screenshots/regional_performance_view.png` | Regional performance bar chart with profit overlay |
| `screenshots/category_profitability_view.png` | Category and sub-category profitability breakdown |
| `screenshots/filter_interaction_view.png` | Dashboard with Region filter applied — cross-filter in action |

---

## Repository Structure

```
part4_tableau_dashboard/
├── data/
│   └── dashboard_sales_data.xlsx
├── tableau/
│   └── executive_dashboard.twbx
├── outputs/
│   ├── dashboard_story.md
│   ├── business_insights.md
│   └── chart_selection_justification.md
├── screenshots/
│   ├── full_dashboard.png
│   ├── sales_trend_view.png
│   ├── regional_performance_view.png
│   ├── category_profitability_view.png
│   └── filter_interaction_view.png
└── README.md
```
