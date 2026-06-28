# Chart Selection Justification
**Dashboard:** Executive Retail Performance Dashboard  
**Analyst:** Kshitiz Malik  
**Purpose:** Documenting the rationale behind every chart type and design decision

---

## Overview

Chart selection is not a stylistic preference — it is a communication decision. Every chart type in this dashboard was chosen because it is the most honest and efficient encoding for the specific data relationship it represents. This document explains each decision, the design principle applied, and the mistake that the chosen approach deliberately avoids.

---

## Chart 1 — Monthly Sales Trend (Line Chart)

**Business Question Answered:** How has revenue evolved month by month across the two-year period, and where do acceleration or deceleration patterns occur?

**Why a Line Chart:** Line charts are the canonical encoding for continuous time-series data. The visual slope of a line communicates rate of change more directly than any alternative. The human eye is calibrated to read the angle of a line as "faster" or "slower," which is precisely the insight leadership needs from a sales trend view.

**Fields and Encoding:**  
- X-axis: Order Date (truncated to Month)  
- Y-axis: SUM(Sales)  
- Colour: Year (to separate 2024 from 2025 for direct comparison)  

**Design Principle Applied:** Preattentive processing — the colour difference between years allows the viewer to simultaneously compare the shape of the curve across periods without needing to read labels for every data point.

**Mistake Avoided:** A bar chart for monthly sales would have directed attention to individual month magnitudes rather than the trend shape, causing viewers to miss the acceleration and deceleration patterns that are the real story.

---

## Chart 2 — Regional Performance (Horizontal Bar Chart)

**Business Question Answered:** Which geographic region generates the most revenue and profit, and how large is the gap between regions?

**Why a Horizontal Bar Chart:** Bar charts are optimal for comparing discrete categorical values against a common quantitative baseline. Horizontal orientation is preferred when category labels are multi-word (North, South, East, West) because it avoids label rotation and improves scannability. The length of each bar encodes magnitude in a way that is immediately comparable.

**Fields and Encoding:**  
- Y-axis: Region  
- X-axis: SUM(Sales) and SUM(Profit) (dual marks)  
- Colour: Metric type (Sales vs Profit)  
- Sort: Descending by sales  

**Design Principle Applied:** Common scale — all bars share the same zero baseline, so the visual length of the bar is a proportional representation of the actual value.

**Mistake Avoided:** A pie chart would have required the viewer to compare arc lengths, which humans do poorly. A map without bar overlay would have communicated geographic position but not quantitative magnitude.

---

## Chart 3 — Category Profitability (Bar Chart with Sub-Category Breakdown)

**Business Question Answered:** Which product categories and sub-categories are profitable, and which are eroding margin?

**Why a Stacked or Side-by-Side Bar Chart:** When the question involves both a parent category and its children (sub-categories), a grouped or colour-encoded bar chart allows the viewer to see both the aggregate (category total) and the composition (sub-category contribution) in a single view.

**Fields and Encoding:**  
- Y-axis: Category / Sub-Category  
- X-axis: SUM(Profit)  
- Colour: Positive vs Negative profit (diverging — green for profit, red for loss)  
- Sort: Ascending so loss-making sub-categories appear visually distinct  

**Design Principle Applied:** Diverging colour scale centred at zero — this immediately signals which bars represent value creation (positive profit) and which represent value destruction (negative profit), without requiring the viewer to read axis labels.

**Mistake Avoided:** A treemap would have shown proportional size by sales or profit but would have hidden the negative-profit sub-categories, since treemaps cannot encode negative values in area.

---

## Chart 4 — Customer Segment View (Bar Chart with Dual Metric)

**Business Question Answered:** How do Consumer, Corporate, and Home Office segments differ in their revenue contribution and profitability?

**Why a Bar Chart:** With only three segments, a bar chart provides a clean, unambiguous comparison. The goal is to surface both scale (how much revenue?) and efficiency (how much of that is profit?). Placing Sales and Profit bars side by side for each segment enables both questions to be answered in a single glance.

**Fields and Encoding:**  
- Y-axis: Customer Segment  
- X-axis: SUM(Sales) and SUM(Profit)  
- Colour: Metric (Sales vs Profit, consistent palette with Chart 2)  

**Design Principle Applied:** Consistency in colour palette across charts — using the same colour for "Sales" across all bar charts reduces cognitive load and helps the viewer build a mental model as they scan the dashboard.

**Mistake Avoided:** A pie chart would have been tempting with only three segments, but a pie cannot encode two metrics simultaneously. The bar chart enables the margin gap between sales and profit to be visually apparent.

---

## Chart 5 — Shipping Performance (Bar Chart — Average Delivery Days)

**Business Question Answered:** Which shipping mode delivers fastest, and which creates operational risk through long delivery windows?

**Why a Bar Chart:** Shipping mode is a discrete category with four levels. Average delivery days is a continuous measure. A bar chart is the most honest encoding for comparing a single quantitative measure across discrete categories.

**Fields and Encoding:**  
- Y-axis: Ship Mode  
- X-axis: AVG(Delivery Days)  
- Colour: Traffic-light encoding (green for fast, amber for acceptable, red for slow)  
- Sort: Ascending so the fastest mode appears at the top  

**Design Principle Applied:** Sorting by the metric of interest — presenting bars in order rather than alphabetical mode name immediately reveals the ranking and the gap between best and worst performing modes.

**Mistake Avoided:** A line chart would have implied a continuous relationship between shipping modes, which does not exist. Ship modes are unordered categories, not sequential values.

---

## Chart 6 — Discount vs Profit (Scatter Plot)

**Business Question Answered:** Is there a relationship between discount level and order-level profit, and if so, how strong is it?

**Why a Scatter Plot:** A scatter plot is the only chart type capable of revealing a correlation between two continuous variables at the order level. It also reveals distributional characteristics — outliers, clusters, and variance — that aggregate charts would hide.

**Fields and Encoding:**  
- X-axis: Discount (individual order level)  
- Y-axis: Profit (individual order level)  
- Colour: Category (to reveal whether the discount-profit relationship varies by category)  
- Reference line at Discount = 0.20 and Profit = 0 to visually anchor the "danger zone"  

**Design Principle Applied:** Dual reference lines to create quadrant interpretation — orders in the bottom-right quadrant (high discount, negative profit) are immediately identifiable as value-destructive.

**Mistake Avoided:** A bar chart of average profit by discount band would have been easier to read but would have obscured the individual order variance and hidden the tail of extremely loss-making orders that are the real risk signal.

---

## Chart 7 — Return Analysis (Bar Chart by Category and Segment)

**Business Question Answered:** Which categories and customer segments generate the most returns, and where is return risk concentrated?

**Why a Bar Chart:** Returns are a count measure (or rate measure) across discrete categories. A bar chart is the clearest way to compare return volumes across categories and segments simultaneously.

**Fields and Encoding:**  
- Y-axis: Category (with segment breakdown via colour or small multiples)  
- X-axis: SUM(Return Flag) or Return Rate (calculated field)  
- Colour: Customer Segment  

**Design Principle Applied:** Small multiples or colour segmentation allows the viewer to identify whether return problems are category-driven (a product quality issue) or segment-driven (an expectation mismatch issue).

**Mistake Avoided:** A line chart would have implied returns change continuously over time. At the category level, the comparison question is cross-sectional, making a bar chart the appropriate choice.

---

## Dashboard Layout Principles

**Five-Zone Layout:** The dashboard is organised into three horizontal rows. The top row contains the two most strategic views (trend and geography). The middle row shows the three operational comparisons (category, segment, shipping). The bottom row presents the two diagnostic views (discount impact and returns).

**Consistent Colour Palette:** A restrained palette of four colours is used across all charts. Blue encodes Sales, Teal encodes Profit, Amber encodes risk signals, and Red encodes loss or return events. This palette remains consistent throughout the dashboard to reduce the cognitive work of re-learning colour meanings on each chart.

**Filter Placement:** All interactive filters (Region, Category, Customer Segment, Date Range, Ship Mode) are placed in a dedicated left-hand filter panel. This avoids filters cluttering the chart space and allows leadership to narrow the dashboard to specific business questions without distorting the layout.

**KPI Cards at Top:** Three headline KPI cards — Total Sales, Total Profit, and Overall Return Rate — appear at the very top of the dashboard. These give context to every chart below. Before examining any trend or comparison, the viewer knows the magnitude of the business being analysed.

**Minimal Decoration:** No decorative borders, gradient fills, or 3D effects are used anywhere in the dashboard. Every visual element serves a data encoding purpose. Removing decoration reduces noise and focuses attention on the data.
