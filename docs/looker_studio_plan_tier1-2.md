# Looker Studio plan: Tier 1 (business health) and Tier 2 (customers and products)

This plan covers business questions 1–12. It describes three things:

1. The cleaned tables to export from Python.
2. The calculated fields to create in Looker Studio.
3. The pages and charts of the report.

**Principle:** do the heavy work in Python and keep Looker Studio thin. Clean, convert currency, resolve customer identity and set scope before upload. Looker Studio then only filters, sums and divides. Blends are used only where two sources must sit on one chart.

---

## 1. Cleaned tables to export

Export each table as a CSV, or load it into Google Sheets or BigQuery. All money is in **USD, excluding tax**. All dates are **store-local** (America/New_York).

| Table | Grain | Built from | Used on pages |
|---|---|---|---|
| `fact_orders` | 1 row per order | orders, refunds, fx, line items, products, 3PL files | 1, 2, 5, 6 |
| `fact_order_lines` | 1 row per order line | line items, orders, products, refunds | 4, 6 |
| `fact_fulfillment` | 1 row per shipment (reships kept) | both 3PL files, orders | 6 |
| `ga4_daily` | date x source/medium | GA4 | 3 |
| `dim_date` | 1 row per day, 2022-12-01 to 2026-11-30 | generated | joined into the fact tables in Python |
| `agg_revenue_bridge` | year x step | `fact_orders` | 1 (waterfall chart) |
| `agg_ga4_funnel` | month x funnel step | `ga4_daily` | 3 (funnel chart) |
| `agg_gateway_products` | SKU | `fact_order_lines`, `fact_orders` | 4 |
| `dim_customers` | 1 row per resolved customer | customers, `fact_orders` | (lookup: buyers, repeat buyers) |
| `dim_product` | 1 row per SKU (current attributes) | products | (lookup) |
| `cleaning_log` | 1 row per cleaning step | all | (documentation) |

### 1.1 `fact_orders`

Exclude test orders here. Keep wholesale and cancelled orders but flag them, so they can be filtered out in Looker Studio and are still available for checks.

| Column | Type | Definition / notes |
|---|---|---|
| order_id, order_number | Text | `Id` and `Name`. Set them to Text in Looker Studio so they are never summed. |
| order_ts, order_date, order_month | Date | Parse every timestamp format and convert it to store-local time *before* taking the date. |
| order_year, order_month_num, order_month_name | Number / Number / Text | For year-on-year pivots. Sort month names by `order_month_num`. |
| order_hour, day_of_week | Number / Text | For the hour-by-weekday heatmap. |
| customer_key | Text | Canonical customer: guest orders and duplicate accounts are resolved to one key, via normalised email. |
| customer_order_seq, is_first_order, customer_type | Number / Bool / Text | `customer_type` is "New" when `customer_order_seq = 1`, otherwise "Returning". Count only non-cancelled, in-scope orders. |
| first_order_month | Date | The month of the customer's first valid order. |
| country, region_iso | Text | ISO-2 country, plus `region_iso` such as `US-CA` or `CA-ON`, for the geo charts. |
| currency, fx_rate | Text / Number | Rate for the order month. Fill missing months before joining. |
| gross_sales_usd | Currency | Subtotal before discount, **with any included VAT/GST removed** (GB, AU), converted to USD. |
| discount_usd | Currency | Order discount. Blanks become 0. |
| net_sales_usd | Currency | gross_sales − discount. This is the revenue base for AOV and margin. |
| shipping_revenue_usd, tax_usd | Currency | Kept separate. Neither counts as revenue. |
| refund_usd | Currency | Deduplicated refunds, absolute values, tax portion removed. **Attributed to the order date** (see the note below). |
| net_revenue_usd | Currency | net_sales − refunds (ex tax and shipping). 0 for voided orders. |
| is_cancelled, is_wholesale, in_scope | Bool | `in_scope` = not test, not wholesale. Cancelled orders are handled with `is_cancelled`. |
| discount_code, discount_type | Text | Types: Welcome, Loyalty, Black Friday, Seasonal sale, Influencer, Affiliate, Pop-up, None. |
| shipping_method, free_ship_threshold, qualified_free_ship | Text / Number / Bool | Threshold is $75 before 2025-03-01 and $85 after (US only). |
| source | Text | web / pos. |
| units, weight_lb | Number | From line items and products. |
| cogs_usd | Currency | Sum of qty x unit cost, using the unit cost in force on the order date. |
| gross_margin_usd | Currency | net_sales − cogs. |
| fulfillment_cost_usd, payment_fee_usd | Currency | From `fact_fulfillment` (reships included), and the fee rule in the data dictionary. Stored now for later contribution-margin work. |
| event_name, is_peak | Text / Bool | Joined from `dim_date`. |

**Refund timing:** refunds are attributed to the *order's* month, so margin stays consistent per order. As a result, the most recent ~6 weeks will look slightly better than reality, because refunds that haven't happened yet are missing. Add a note on page 1. Finance would report refunds by refund date instead. If you ever need that view, keep `fact_refunds` as an extra table.

**Cancellations:** if a cancelled order has a refund record, do not subtract it twice. Either drop the order from revenue (voided) or keep it and subtract its refund, but not both.

### 1.2 `fact_order_lines`

order_line_id, order_id, order_date, order_month, customer_key, is_first_order, customer_type, country, in_scope, is_cancelled, sku, product_title, colour, category, qty, unit_price_usd, line_gross_usd, line_discount_usd, line_net_usd (ex tax), unit_cost_usd, line_cogs_usd, line_margin_usd, refund_allocated_usd, has_refund, refund_reason.

- Clean SKUs before joining to products: trim, upper-case, replace `_` with `-`. Recover blank SKUs from the product title (remove the ` / Colour` suffix).
- Use one current row per SKU for attributes. For cost, apply the effective-dated unit cost.
- Partial refunds don't say which item was returned. Allocate each order's refund to its lines in proportion to `line_net_usd`, and say so in the page 6 footnote.

### 1.3 `fact_fulfillment`

order_id, order_number, ship_date, vendor (FulfillRight / Parcelwise), carrier, service, is_reship, weight_lb, pick_pack_usd, packaging_usd, postage_usd, surcharges_usd, total_cost_usd, country, is_peak_season.

- Put both vendors into one schema. Convert ounces to lb. The order key is the number: strip `#` and `EMB-`.
- Remove exact duplicate rows, but **keep reships**: they are real extra cost.

### 1.4 `ga4_daily`

date, source_medium, source, medium, channel_group_simple (Paid Search, Paid Social, Organic Search, Organic Social, Email/SMS, Affiliate, Influencer, Referral, Direct, Unassigned), sessions, total_users, new_users, engaged_sessions, add_to_carts, checkouts, purchases, purchase_revenue_usd.

- Parse the `YYYYMMDD` dates and standardise source/medium (lower-case, map known variants).
- **Check for missing dates** and record any gaps. They need an annotation on page 3.

### 1.5 `dim_date`

date, year, quarter, month, month_name, iso_week, day_of_week, is_weekend, event_name, is_peak, days_to_black_friday.

Event names: Black Friday-Cyber Monday, BF Early Access (the 8 days before), December Peak (1–20 Dec), Post-Cutoff (21–31 Dec), Valentine's (5–13 Feb), Mother's Day (12–2 days before), Summer Sale (10–17 Jul), Regular.

### 1.6 Small pre-aggregated tables

- **`agg_revenue_bridge`**: year, step_order, step, amount_usd, with the steps Gross sales → Discounts (−) → Cancellations (−) → Refunds (−) → Net revenue. The waterfall chart reads it directly. Include `year` so a year filter control can drive it.
- **`agg_ga4_funnel`**: month, month_start (a date, so the date control filters it), step_order, step (Sessions, Add to cart, Checkout, Purchase), value. This long format suits the funnel chart.
- **`agg_gateway_products`**: sku, product_title, category, first_order_customers, pct_reordered_365d, avg_days_to_2nd_order. Only count customers with at least 365 days of history, so recent buyers don't drag the rates down.

---

## 2. Looker Studio setup

### Upload

1. Run `notebooks/01_clean_and_model.ipynb` so `data/processed/` is current.
2. In Looker Studio, choose **Create → Data source → File Upload**. Upload each CSV as its own data source, named after the table (for example `fact_orders`). Each file is well under the 100 MB per-file limit.
3. You don't need to upload `dim_date`, `dim_product` or `cleaning_log`. Their useful fields are already joined into the fact tables. `cleaning_log` can go on an optional "About the data" page.
4. Create a blank report, add the data sources, and name it "Emberlane Home Co. – Sales performance (Q1–12)".

The export is prepared for Looker Studio: booleans are written as `true`/`false`, dates as `YYYY-MM-DD`, timestamps as `YYYY-MM-DD HH:MM:SS`, and money is rounded.

### Field types

- **Data sources:** one per table. Set the field types:
  - Dates → Date
  - `*_usd` → Currency (USD)
  - rates → Percent
  - IDs → Text
  - `region_iso` → Country subdivision (1st level)
  - `country` → Country
  - `order_month`, `first_order_month`, `month` → Text. For monthly time series, use `order_date` (or `month_start`) with the **Year Month** type instead, so the date control and previous-year comparison work.
  - `order_year`, `order_month_num`, `order_hour` → Number, with aggregation set to None (they are dimensions).
- **Report-level filter** (File → Report settings): `in_scope = true` on the order and line sources. Add a page-level filter `is_cancelled = false` wherever counts of orders or AOV are shown.
- **Global controls** in a header band on every page: date range (default: last 12 complete months), Country, Customer type (New/Returning).
- **Year-on-year:** in scorecards and time series, set *Comparison date range → Previous year*. The data ends on 30 Nov 2026, so "year to date" means Jan–Nov. Label it that way.

### Calculated fields

Create these in the data source so every chart uses the same definitions.

| Field | Formula |
|---|---|
| Orders | `COUNT(order_id)` (one row per order, so this equals a distinct count and adds up cleanly across file parts) |
| Net Revenue | `SUM(net_revenue_usd)` |
| AOV | `SUM(net_sales_usd) / COUNT(order_id)` |
| New Customers | `SUM(CASE WHEN is_first_order = "true" THEN 1 ELSE 0 END)` (each customer has exactly one first order) |
| Returning Revenue Share | `SUM(CASE WHEN customer_type = "Returning" THEN net_revenue_usd ELSE 0 END) / SUM(net_revenue_usd)` |
| Discount Rate | `SUM(discount_usd) / SUM(gross_sales_usd)` |
| Refund Rate | `SUM(refund_usd) / SUM(net_sales_usd)` |
| Gross Margin % | `SUM(gross_margin_usd) / SUM(net_sales_usd)` |
| % Orders With Code | `SUM(CASE WHEN discount_type != "None" THEN 1 ELSE 0 END) / COUNT(order_id)` |
| Free-Ship Qualified % | `SUM(CASE WHEN qualified_free_ship = "true" THEN 1 ELSE 0 END) / COUNT(order_id)` |
| Order Value Bucket | `FLOOR(net_sales_usd / 5) * 5` (a dimension, used to build histograms) |
| Peak Revenue Share | `SUM(CASE WHEN is_peak = "true" THEN net_revenue_usd ELSE 0 END) / SUM(net_revenue_usd)` (holiday peak: BF Early Access, Black Friday-Cyber Monday, December Peak) |
| Conversion Rate (GA4) | `SUM(purchases) / SUM(sessions)` |
| Add-to-Cart Rate | `SUM(add_to_carts) / SUM(sessions)` |
| Checkout Completion | `SUM(purchases) / SUM(checkouts)` |
| Fulfilment Cost / Order | `SUM(total_cost_usd) / SUM(CASE WHEN is_reship = "false" THEN 1 ELSE 0 END)` (each order has exactly one original shipment) |
| Reship Rate | `SUM(CASE WHEN is_reship = "true" THEN 1 ELSE 0 END) / SUM(CASE WHEN is_reship = "false" THEN 1 ELSE 0 END)` (at most one reship per order) |
| Units / Order | `SUM(units) / COUNT(order_id)` on `fact_orders` |

---

## 3. Pages

Tier 1 is pages 1–3 and Tier 2 is pages 4–6. Each page answers specific numbered questions.

### Page 1: Executive overview (Q1, Q2, Q4)
*Is the business growing, and how much revenue do we keep?*

| Position | Chart | Setup |
|---|---|---|
| Top row | 6 scorecards | Net Revenue, Orders, AOV, New Customers, Returning Revenue Share, Refund Rate. Each compares with the previous year. |
| Middle left (wide) | Combo chart | Dimension `order_date` as Year Month. Bars: Net Revenue. Line: Orders on the right axis. Compare with the previous year. |
| Middle right | Waterfall | `agg_revenue_bridge`: steps in order, filtered by a Year drop-down. |
| Bottom left | Stacked column | `order_date` (Year Month) x `customer_type`, metric Net Revenue. Shows the new vs returning mix shifting over time. |
| Bottom right | Pivot table with heatmap | Rows: `order_month_name`, sorted by `order_month_num`. Columns: `order_year`. Metric: Net Revenue. Gives year-on-year by month at a glance. |
| Footnote | Text | "Refunds attributed to order month; last ~6 weeks incomplete." |

### Page 2: Seasonality and markets (Q3, Q5)
*How big are the peaks, and where are the customers?*

| Position | Chart | Setup |
|---|---|---|
| Top left | Time series (daily) | Net Revenue by `order_date`, with a breakdown by `is_peak` or colour by event. Add a 7-day moving average as a second metric. |
| Top right | Clustered bar | Dimension `event_name` (excluding Regular), breakdown `order_year`, metric Net Revenue. Shows whether each peak is bigger than last year's. |
| Middle | Scorecards | Peak Revenue Share; Black Friday-Cyber Monday AOV vs Regular AOV; December Peak revenue. |
| Middle right | Pivot heatmap | Rows: `order_hour`. Columns: `day_of_week`. Metric: Orders. Useful later for ad scheduling and email send times. |
| Bottom left | Geo chart | `country`, Net Revenue (USD). |
| Bottom middle | Geo chart (US region) | `region_iso`, Net Revenue, with the map zoom set to the United States. |
| Bottom right | Table | Country: Net Revenue, share, Orders, AOV, year-on-year change. Add bars for share. |

### Page 3: Traffic and conversion (Q6)
*How many visitors come, and where do they drop out?*

| Position | Chart | Setup |
|---|---|---|
| Top row | Scorecards | Sessions, Conversion Rate, Add-to-Cart Rate, Checkout Completion, each vs the previous year. |
| Middle left | Funnel chart | `agg_ga4_funnel`: step x value, sorted by `step_order`. Set the chart's date dimension to `month_start` so the date control filters it. |
| Middle right | Time series | Sessions (bars) and Conversion Rate (line, right axis), by month. |
| Bottom left | Table | `channel_group_simple` → `source_medium`: Sessions, New users %, Conversion Rate, Purchase revenue. Top 20 rows, with a heatmap on Conversion Rate. |
| Bottom right | Blended time series | **Blend** `ga4_daily` (date, purchases) with `fact_orders` (order_date, Orders), joined on date with a left outer join. Plot both by month to show the tracking gap between GA4 and Shopify. |
| Footnote | Text | Annotate any GA4 date gaps you found during cleaning. |

### Page 4: Products and margin (Q7, Q8)
*What sells, what earns money, and what brings people back?*

| Position | Chart | Setup |
|---|---|---|
| Top row | Scorecards | Net Sales, Gross Margin %, Units / Order, number of active SKUs. |
| Middle left | Treemap | category → product_title. Size: `line_net_usd`. Colour: Gross Margin %. |
| Middle right | Scatter (bubble) | One bubble per product. X: net sales. Y: Gross Margin %. Bubble size: units. Colour: category. High revenue with low margin stands out. |
| Lower left | 100% stacked bar | Dimension `customer_type` (New / Returning), breakdown category, metric `line_net_usd`. |
| Lower right | Table | `agg_gateway_products`: product, first-order customers, % reordered within 365 days, average days to 2nd order. Shows which first purchases turn buyers into repeat customers. |
| Bottom | Time series | Net sales by month, broken down by category. Shows seasonal candles and gift-set peaks. |

### Page 5: Promotions and shipping policy (Q10, Q12)
*What do discounts cost, and is the free-shipping threshold working?*

| Position | Chart | Setup |
|---|---|---|
| Top row | Scorecards | Discount spend, Discount Rate, % Orders With Code, AOV with code vs without (two scorecards with a filter each). |
| Middle left | Stacked area / column | Discount spend by month, broken down by `discount_type`. |
| Middle right | Table | `discount_type` → `discount_code`: Orders, discount $, Discount Rate, AOV, % first orders. Sort by discount $. |
| Bottom left | Bar chart (histogram) | US orders only. Dimension: Order Value Bucket ($0–200). Breakdown: `free_ship_threshold` ($75 / $85). Metric: Orders, shown as % of total. Look for a bunching of orders just above each threshold. |
| Bottom right | Scorecards, before vs after | Mar–Aug 2024 vs Mar–Aug 2025 (season-matched): AOV, Free-Ship Qualified %, shipping revenue per order, and Conversion Rate from GA4. |
| Footnote | Text | Before/after is descriptive. It doesn't prove causation, because other things changed between the two periods. |

### Page 6: Fulfilment, returns and operations (Q9, Q11)
*What does it cost to get an order out the door, and what comes back?*

| Position | Chart | Setup |
|---|---|---|
| Top row | Scorecards | Fulfilment Cost / Order, fulfilment cost as a % of net sales (blend with `fact_orders` on order_id, or precompute in `fact_orders`), Reship Rate, Refund Rate. |
| Middle left | Time series | Fulfilment Cost / Order by month, broken down by `vendor`. The June 2024 switch is visible. |
| Middle right | Bar chart | Fulfilment Cost / Order by country, and a second bar chart by weight band (0–1, 1–3, 3–6, 6+ lb). |
| Lower left | Stacked bar | Cost components (pick/pack, packaging, postage, surcharges), Peak vs Off-peak. |
| Lower right | Bar chart | Refund Rate by category, from `fact_order_lines` (`refund_allocated_usd / line_net_usd`). |
| Bottom | 100% stacked bar + table | Refund reasons by category; top 10 products by refunded $. |
| Footnote | Text | Refunds are allocated to lines in proportion to line value, because partial refunds don't name the item. |

---

## 4. Build order and checks

1. Build the tables in `notebooks/01_clean_and_model.ipynb`, which writes them to `data/processed/`, with a cleaning step per raw file and a modelling step per output table.
2. **Reconcile before uploading.** Check that these match across tables, within rounding:
   - Order count and net revenue per year: `fact_orders` vs the sum of `fact_order_lines`.
   - Refund totals vs the deduplicated refunds file.
   - Fulfilment rows that join to orders: should be 100%.
3. Upload, set field types, add the calculated fields, then build the pages in order 1 → 6.
4. **Check the report in Looker Studio.** With the same filters (date range, in-scope), the yearly totals on page 1 must match the Python reconciliation table exactly. If they don't, the cause is usually a filter (cancelled orders, wholesale) or an ID field typed as a number.
5. Style: one colour per measure family (revenue, margin, cost), the same date control on every page, and question numbers in small text under each page title, so the report follows the business questions.

## 5. Hand-off to the follow-up repositories

The tables are built once here and are designed to be reused by the CAC, LTV and scaling projects:

- `customer_key`, `customer_order_seq` and `first_order_month` give each customer's purchase history and first-order month.
- `cogs_usd`, `fulfillment_cost_usd`, `payment_fee_usd` and `refund_usd` give per-order costs beyond product margin.
- Each order's marketing channel is not derived here. The CAC project adds it from the order's tracking parameters, referrer, discount code and POS source, keyed on `order_id`.
