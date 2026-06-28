# Business Insights Report
**Prepared for:** Retail Leadership Team  
**Dashboard:** Executive Retail Performance Dashboard  
**Data Coverage:** January 2024 – December 2025  
**Analyst:** Kshitiz Malik

---

## Calculated Fields Reference

The following calculated fields were built in Tableau to enable deeper analysis:

| Field Name | Formula Logic | Business Purpose |
|---|---|---|
| **Profit Margin** | `[profit] / [sales]` | Reveals true profitability efficiency per rupee of revenue |
| **Cost** | `[sales] - [profit]` | Isolates the cost component embedded in each transaction |
| **Average Order Value** | `SUM([sales]) / COUNTD([order_id])` | Tracks whether order sizes are growing or shrinking over time |
| **Return Rate** | `SUM([return_flag]) / COUNT([order_id])` | Flags product or segment quality risk through return behaviour |
| **Shipping Delay Bucket** | Conditional: Same Day / Fast (1–2 Days) / Standard (3–4 Days) / Slow (5–6 Days) / Very Slow (7+ Days) | Converts numeric delivery days into human-readable operational bands |

---

## Insight 1 — Sales Trend: Seasonal Acceleration in Year-End Quarters

**Observation:** Monthly sales figures reveal a pronounced ramp-up pattern during the third and fourth quarters of both 2024 and 2025, with month-on-month growth exceeding 18% in certain peak months.

**Data Evidence:** Aggregate sales across the two-year window total ₹21.7 crore. Months between October and December consistently index above the annual monthly average.

**Business Interpretation:** Consumer and corporate buying cycles align with year-end budget spends and festive purchasing in the Indian retail context, creating predictable revenue waves.

**Recommended Action:** Initiate inventory pre-positioning and marketing campaign activation no later than mid-September each year to capture the full benefit of year-end demand. Negotiate flexible inventory contracts with suppliers to avoid stockouts during peak windows.

---

## Insight 2 — Regional Performance: South Region Leads, East Underperforms

**Observation:** The South region generates the highest revenue of any zone (₹6.47 crore), while the East region records the lowest sales contribution (₹4.89 crore) despite comparable order volumes.

**Data Evidence:**  
- South: ₹6,469,370 in sales  
- North: ₹5,455,580  
- West: ₹4,890,898  
- East: ₹4,885,916  

**Business Interpretation:** South's strong performance likely reflects higher-value technology and furniture orders from metro cities such as Hyderabad and Bengaluru. East's gap is not purely volume-driven — average order value is lower, pointing to a mix-shift problem.

**Recommended Action:** Deploy a targeted upsell and cross-sell playbook in East region states (West Bengal, Odisha, Bihar, Assam) with a focus on technology accessories, which carry high margins and are currently underrepresented in the East basket.

---

## Insight 3 — Category Profitability: Technology Dominates, Furniture Trails

**Observation:** Technology contributes ₹2.80 crore in profit on ₹15.39 crore of sales — a margin rate of approximately 18.2%. Furniture generates only ₹35.6 lakh profit from ₹5.16 crore in sales, implying a margin of under 7%.

**Data Evidence:**  
- Technology Profit: ₹28,043,309  
- Office Supplies Profit: ₹1,705,167  
- Furniture Profit: ₹3,557,835  

**Business Interpretation:** Furniture's thin margin is driven by heavy discounting on tables and bookcases, and a structurally high return rate (7.67%) compared to other categories.

**Recommended Action:** Conduct a sub-category audit within Furniture. Consider phasing out or repricing the Tables and Bookcases lines, which are primary margin drains. Increase promotional investment in Copiers and Accessories — the two highest-margin sub-categories.

---

## Insight 4 — Sub-Category View: Accessories and Copiers Drive Disproportionate Profit

**Observation:** Within Technology, Accessories and Copiers generate outsized profits relative to their order volume. Bookcases and Tables within Furniture frequently record negative profit at order level.

**Data Evidence:** Several individual Furniture orders with discounts at 30%+ show negative profit, dragging the category average down substantially.

**Business Interpretation:** The business is cross-subsidising low-margin Furniture SKUs with Technology profits. This is not sustainable if the Furniture product mix is not corrected.

**Recommended Action:** Implement a minimum margin floor policy — no order should be approved with a discount level that pushes margin below 5%. Flag and escalate all orders projecting negative profit before fulfilment.

---

## Insight 5 — Customer Segment Behaviour: Home Office Is the Hidden Champion

**Observation:** Home Office segment contributes the highest sales (₹7.45 crore) and the highest profit (₹1.16 crore), despite being perceived as a smaller segment than Corporate.

**Data Evidence:**  
- Home Office Sales: ₹74,500,746 | Profit: ₹11,555,047  
- Corporate Sales: ₹70,630,732 | Profit: ₹10,720,684  
- Consumer Sales: ₹71,886,173 | Profit: ₹11,030,581  

**Business Interpretation:** Home Office buyers tend to purchase fewer units per order but accept less discounting, preserving margins. This segment warrants dedicated retention strategies.

**Recommended Action:** Create a Home Office loyalty programme with early access to new product launches and volume-based rebates. Assign a dedicated account management layer for repeat Home Office buyers generating above ₹5 lakh annually.

---

## Insight 6 — Discount Impact: Beyond 20% Discount, Profit Turns Negative on Average

**Observation:** Orders carrying a discount above 30% show a negative average profit per order of approximately ₹1,601. Even at the 21–30% band, average profit per order falls to ₹3,181 — 76% lower than zero-discount orders.

**Data Evidence:**  
- 0% Discount: Avg Profit ₹13,203  
- 1–10% Discount: Avg Profit ₹10,010  
- 11–20% Discount: Avg Profit ₹6,336  
- 21–30% Discount: Avg Profit ₹3,181  
- 30%+ Discount: Avg Profit –₹1,601  

**Business Interpretation:** Discounting beyond 20% is value-destructive. Approvals for large discounts are likely driven by sales-team targets rather than strategic account needs.

**Recommended Action:** Cap field-level discount authority at 20%. Discounts in the 21–30% range should require regional manager sign-off. Any discount above 30% must be escalated to the commercial head with a documented strategic justification.

---

## Insight 7 — Shipping Performance: Standard Class Creates Operational Risk

**Observation:** Standard Class shipments average 4.71 delivery days, with a non-trivial tail of orders exceeding 7 days. First Class averages just 1.77 days.

**Data Evidence:** Average delivery days by mode:  
- Same Day: 0.40  
- First Class: 1.77  
- Second Class: 2.68  
- Standard Class: 4.71  

**Business Interpretation:** Standard Class, the most commonly used shipping mode, creates the highest customer experience risk. Long delivery windows in the 7+ day tail likely correlate with lower customer ratings.

**Recommended Action:** Negotiate SLA enforcement clauses with logistics partners for Standard Class shipments. Introduce automatic upgrade triggers — if Standard Class delivery is projected beyond 5 days, auto-upgrade to Second Class at no extra cost to the customer.

---

## Insight 8 — Return Pattern: Furniture Returns Are a Business Risk Signal

**Observation:** Furniture records a 7.67% return rate — more than double the Technology rate (3.03%) and significantly above Office Supplies (3.65%).

**Data Evidence:** Returns across the 4,200 order dataset show clear category concentration. Of the 191 returned orders, Furniture's share is disproportionate relative to its order count.

**Business Interpretation:** High Furniture return rates suggest product quality inconsistencies, inaccurate product descriptions, or category-level expectation mismatches at purchase. Returns in Furniture erode both margin and customer lifetime value simultaneously.

**Recommended Action:** Commission a root-cause analysis of Furniture returns, segmented by sub-category and supplier. Prioritise inspection of Tables and Bookcases, as these sub-categories carry both the highest return rate and the lowest profit margin. Consider introducing a pre-delivery quality inspection for high-value Furniture orders.

---

## Summary Risk and Opportunity Matrix

| Theme | Status | Priority |
|---|---|---|
| Year-end sales acceleration | Opportunity | High — plan early |
| East region underperformance | Risk | High — strategic intervention |
| Technology margin leadership | Opportunity | Medium — protect and grow |
| Furniture return rate | Risk | High — root cause urgent |
| Discount policy above 30% | Risk | Critical — cap immediately |
| Home Office segment potential | Opportunity | High — build loyalty |
| Standard Class delivery tail | Risk | Medium — SLA enforcement |
| Sub-category mix in Furniture | Risk | Medium — SKU rationalisation |
