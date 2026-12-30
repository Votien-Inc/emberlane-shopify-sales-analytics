# Dashboard walk-through: Emberlane Home Co. sales performance (Q1–12)

**Report:** [Emberlane Home Co. – Sales performance (Q1–12)](https://datastudio.google.com/u/0/reporting/2b84a5da-b6d4-4675-a077-f1e0f1adc61c) in Looker Studio. It is private to the owner until shared.

This document explains what the dashboard contains, how it was built, and why each chart looks the way it does. Read it next to the report. The design spec is [looker_studio_plan_tier1-2.md](looker_studio_plan_tier1-2.md), and the questions are in [business_questions.md](business_questions.md).

Every figure quoted here comes from the dashboard itself (scorecards, tooltips, tables) or from [01_clean_and_model.ipynb](../notebooks/01_clean_and_model.ipynb).

---

## 1. How the pieces fit together

```
data/raw/  (messy Shopify, GA4, 3PL, finance exports)
   │  notebooks/01_clean_and_model.ipynb  → cleans, merges, reconciles
   ▼
data/processed/  (star schema, USD ex-tax)
   │  uploaded as CSV data sources
   ▼
Looker Studio report: 6 pages, one per group of questions
```

### Data sources in the report

| Data source | Grain | Used on |
|---|---|---|
| `fact_orders` | one row per order (83,228 rows) | pages 1, 2, 5, 6 (scorecards) |
| `fact_order_lines` | one row per order line (127,940 rows) | pages 4, 6 |
| `fact_fulfillment` | one row per 3PL shipment (80,491 rows) | page 6 |
| `ga4_daily` | one row per day × channel | pages 3, 5 |
| `agg_revenue_bridge` | gross → net revenue steps | page 1 (waterfall) |
| `agg_ga4_funnel` | funnel step × month | page 3 |
| `agg_gateway_products` | first-order product → repeat rate | page 4 |

Looker Studio's file upload takes files under 100 MB, but large files upload slowly and sometimes fail. So `fact_orders`, `fact_order_lines` and `fact_fulfillment` were split into files of about 5–6 MB each and **added to the same data source**. Each data source still behaves as one table. Those temporary split files were deleted after upload, and the originals in `data/processed/` are unchanged.

### Does the dashboard match Python?

The notebook ends with reconciliation checks: order counts and net revenue per year agree between `fact_orders` and `fact_order_lines`, refunds agree with the de-duplicated refunds file, and every shipment joins to an order. It prints **"All reconciliation checks passed."** The dashboard's headline Net Revenue of **$7.81M** matches the notebook's net revenue of 7,813,416.85, and the waterfall's Total bar shows exactly 7,813,416.85.

---

## 2. Calculated fields

These live in the data sources, so every chart uses one definition.

| Source | Field | What it means |
|---|---|---|
| fact_orders | Orders, Net Revenue, AOV | Distinct orders; sum of net revenue; net sales ÷ orders |
| fact_orders | New Customers, % First Orders | Customers whose first order falls in the period |
| fact_orders | Returning Revenue Share | Revenue from returning customers ÷ all revenue |
| fact_orders | Discount Rate, % Orders With Code | Discount $ ÷ gross sales; orders with any code ÷ all orders |
| fact_orders | Peak Revenue Share | Revenue on holiday-peak days (BF Early Access, Black Friday-Cyber Monday, December Peak) ÷ net revenue |
| fact_orders (chart-level, page 2) | AOV Black Friday-Cyber Monday, AOV Regular days | Net sales ÷ orders, counting only orders whose `event_name` is "Black Friday-Cyber Monday" (or "Regular") |
| fact_orders | Order Value Bucket | Net sales rounded down to $5, for the histogram |
| fact_orders | Threshold Period | "Before: Mar–Aug 2024 ($75)" or "After: Mar–Aug 2025 ($85)", blank otherwise |
| fact_order_lines | Net Sales, Gross Margin %, Units / Order, Active SKUs | Product-level sales and margin |
| fact_order_lines | Refunded $, Refund Rate | Allocated refunds; refunds ÷ net sales |
| fact_order_lines | Is Valid Line | In scope and not cancelled |
| ga4_daily | Conversion Rate, Add-to-Cart Rate, Checkout Completion | Purchases ÷ sessions; add-to-carts ÷ sessions; purchases ÷ checkouts |
| ga4_daily | Session Date, Threshold Period | Date field for time controls; same before/after split as orders |
| fact_fulfillment | Fulfilment Cost / Order, Reship Rate, Ship Date | Cost ÷ orders shipped; reshipped orders ÷ orders |

**Counts are sums, not distinct counts.** Order counts are written as `COUNT(order_id)` or `SUM(CASE WHEN … THEN 1 ELSE 0 END)` rather than `COUNT_DISTINCT`. This is exact because of how the tables are built: `fact_orders` has one row per order, every first order belongs to a different customer, and in `fact_fulfillment` every order has exactly one original shipment (`is_reship = "false"`) and at most one reship. So Fulfilment Cost / Order divides by original shipments, and Reship Rate is reships ÷ original shipments. Units / Order on page 4 now comes from `fact_orders` (`SUM(units) / COUNT(order_id)`, 1.7) instead of the order lines. Section 4 explains why.

**Peak Revenue Share changed from the plan.** The plan first defined it as Black Friday-Cyber Monday only. The report uses the `is_peak` flag from `dim_date`, which covers the whole holiday peak (three events). The plan has been updated to match.

---

## 3. Filters

| Filter | Level | Why |
|---|---|---|
| Valid orders (`in_scope` and not cancelled) | Report, on `fact_orders` | Leaves out wholesale, test and cancelled orders, so every page counts the same orders |
| Valid lines | Pages 4 and 6, on `fact_order_lines` | The same rule at line level |
| Has discount code / No discount code | Page 5, one per AOV scorecard | Splits AOV into with-code and without-code |
| US orders under $200 | Page 5 histogram | US only, because the free-shipping threshold is a US policy; capped at $200 so the area near the threshold is readable |
| Threshold periods only | Page 5 before/after table | Keeps only Mar–Aug 2024 and Mar–Aug 2025, so the same months are compared |
| GA4 threshold periods only | Page 5 GA4 table | The same, for sessions and conversion |

`fact_fulfillment` has **no** in-scope filter, because the 3PL invoices every shipment, including reships. The page 6 footnote says so.

---

## 4. Workarounds worth knowing

- **"None" is text, not empty.** In the CSV, `discount_type` holds the literal word `None` for orders without a code. A plain "is null" filter misses those rows, so the no-code filter uses the RegExp `(?i)^(none)?$`, which catches both `None` and blanks.
- **Booleans arrive as text.** Flags are written `true` / `false`. Formulas compare against the text, for example `is_peak = "true"`.
- **Blends join on month text.** The page 3 chart comparing GA4 purchases with Shopify orders blends the two sources on a `YYYY-MM` month field. Date fields don't join reliably across uploaded CSVs.
- **Year-on-year needs a date range.** Scorecard comparison arrows only show once a date range is chosen in the header control. With "All time" there is no previous period to compare against.
- **Value colours are report-wide.** Looker Studio assigns a dimension value the same colour on every page. "New" is mapped to light grey so that "Returning" stands out in blue on page 1. Category and country values were left unmapped, because mapping them would recolour charts on other pages.
- **The state map needs a geo-typed field.** `region_iso` holds ISO 3166-2 codes (US-CA, CA-BC, AU-NSW). It arrived as text, and the geo chart only lists geo fields, so its type in the `fact_orders` data source was changed to *Geo › Country subdivision (1st level)*. The map zooms to the US by default.
- **"Data quality" warnings came from distinct counts.** Each large table is several uploaded files merged into one data source. Looker Studio totals the files separately and then combines them, and it can't promise that a `COUNT_DISTINCT` stays exact when it does that, so it flagged those charts with "Data aggregation issue: bad reaggregation". The numbers were in fact right (81,740 orders, AOV $99.84 and 46,805 new customers all match the processed data), but the formulas were rewritten as sums (section 2) and the warnings are gone. The one left is **Active SKUs** on page 4: counting different products can't be done as a sum. Its value, 47, matches the processed data.
- **Editing tip.** The report is laid out in sections (rows). Clicking empty space inside a row selects the row, not the chart. Click on the chart's bars or lines to select the chart.

---

## 5. Page by page

Each page header names the questions it answers. Each chart title states the takeaway in words, without figures, so it stays true when a date range or filter is applied. Section 6 explains why.

The figures in this section are **all-time readings** (no date range selected), taken from the scorecards and tooltips. They will differ once a date range is chosen.

### Page 1: Executive overview (Q1, Q2, Q4)

**Scorecards:** Net Revenue $7.81M · Orders 81.7K · AOV $99.84 · New Customers 46.8K · Returning Revenue Share 40.9% · Refund Rate 4.3%.

| Chart | Title | What it shows (all-time figures) |
|---|---|---|
| Combo: monthly net revenue (bars) and orders (line) | *Net revenue grows every year, with a peak every Nov–Dec* | Q1: steady growth with a clear holiday cycle |
| Waterfall: gross → net | *Refunds and discounts take the most out of gross sales* | Q2: from about $8.63M gross, discounts take $333,880, cancellations $132,949 and refunds $347,530, leaving $7,813,417 |
| Stacked column: new vs returning revenue by month | *Returning customers' share of revenue keeps growing* | Q4: the business depends less and less on new buyers each month |
| Pivot heatmap: month × year | *Every month of 2024 and 2025 beat the same month a year earlier* | Q1: the year-on-year comparison at a glance (2024 total $1.92M, 2025 $2.49M; 2022 is only one month). This title keeps its years because it describes fixed history |

**Waterfall year filter.** The drop-down under the first row is labelled *Waterfall year (filters the waterfall only)*. The waterfall comes from `agg_revenue_bridge`, a small summary table with a year column and no dates, so the header date range can't filter it; this drop-down does instead. A Looker Studio filter only affects charts that use the same data source, so no other chart on the page reacts to it. Choosing 2025, for example, shrinks the waterfall total to about $2.4M while the rest of the page stays on all time.

### Page 2: Seasonality and markets (Q3, Q5)

**Scorecards:** Net Revenue $7.81M · Orders 81.7K · AOV $99.84 · Peak Revenue Share 12.9% · AOV on BFCM $100.21 · AOV regular days $100.55.

| Chart | Title | What it shows (all-time figures) |
|---|---|---|
| Daily net revenue | *Revenue spikes every late November, at the start of the holiday peak* | Q3: spikes fall on Black Friday weekend (for example 30 Nov 2025) |
| Clustered bar: event × year | *December Peak is the biggest event; most grow each year* | Q3: December Peak is the largest event (about $180K in 2025) |
| Geo map: revenue by country | *Revenue is concentrated in the US; CA, AU and GB follow, in that order* | Q5 |
| Geo map: revenue by US state (`region_iso`) | *In the US, California and Texas bring in the most revenue* | Q5: the US states that bring in the most revenue, for targeting US ads |
| Pivot heatmap: hour × weekday (orders) | *Orders by hour and weekday: quietest overnight, busiest from mid-morning* | Useful for email send times and ad scheduling later |
| Country table with bars | *The US brings in most of the revenue; CA, AU and GB are small* | Q5: market ranking with orders and AOV |

**The two AOV scorecards answer the Q3 "do shoppers spend more at Black Friday?" part.** They don't: AOV on Black Friday-Cyber Monday days ($100.21) is almost the same as on regular days ($100.55). The peak brings more orders, not bigger baskets.

### Page 3: Traffic and conversion (Q6)

**Scorecards:** Sessions 6.4M · Conversion Rate 1.1% · Add-to-Cart Rate 6.5% · Checkout Completion 45.2%.

| Chart | Title | What it shows (all-time figures) |
|---|---|---|
| Combo: monthly sessions and conversion rate | *Conversion rate has climbed steadily as sessions grew* | Traffic growth hasn't diluted conversion |
| Funnel | *Biggest drop: few sessions get as far as add to cart* | The leak is on product pages, before checkout |
| Channel table (heatmap on conversion) | *Email/SMS converts best; Organic Social converts worst* | Owned channels convert best; social converts worst |
| Blend: GA4 purchases vs Shopify orders | *GA4 purchases track Shopify orders closely, a little below them* | GA4 under-records purchases, so use Shopify for order counts |

The footnote records the GA4 gap of 12–19 Feb 2024, found during cleaning.

### Page 4: Products and margin (Q7, Q8)

**Scorecards:** Net Sales $8.16M · Gross Margin % 66.0% · Units / Order 1.7 · Active SKUs 47.

Net Sales here ($8.16M) is line value after discounts and **before refunds**, so it is higher than the $7.81M net revenue on page 1. The footnote explains this.

| Chart | Title | What it shows (all-time figures) |
|---|---|---|
| Treemap: category → product | *Candles and Bedding are the largest blocks of net sales* | Q7: where revenue sits (for example Amber Hearth Candle: $304,762 at 71.75% margin) |
| Bubble: net sales × gross margin | *Top sellers have high margins; low-margin items sell little* | Q7: no big seller is a low-margin trap. Bubbles are coloured by category: the four largest, at about 72%, are Candles; Bedding sits lower, at about 63–66% |
| Gateway-products table | *Candles are the most common first purchase; see the repeat rate column for who comes back* | Q8: which first purchases lead to a second order |
| Monthly net sales by category | *Candles lead every category, month after month* | Seasonality by category |
| 100% stacked bar: new vs returning × category | *Returning customers spend more of their basket on Candles; new customers lean to Bedding* | Q8: what each group buys |

### Page 5: Promotions and shipping policy (Q10, Q12)

**Scorecards:** Discount spend $329.28K · Discount Rate 3.9% · % Orders With Code 27.7% · AOV with code $92.50 · AOV without code $102.65.

| Chart | Title | What it shows (all-time figures) |
|---|---|---|
| Histogram: US orders under $200, by $5 bucket, coloured by threshold | *Most US orders fall well below the free-shipping threshold ($75, later $85)* | Q12: the peak sits at $35–45 under both thresholds (4,756 orders in the $40 bucket under $85) |
| Before/after table | *After the threshold rose to $85, AOV went up but the free-ship share barely moved* | Q12: AOV rose; free-ship share went from 38.23% to 37.49%; shipping revenue per order went from $4.81 to $5.54 |
| Discount-code table | *WELCOME10 brings the most orders and the most discount spend* | Q10: WELCOME10 cost $116,990 |
| Monthly discount spend by type | *Discount spend spikes each Black Friday-Cyber Monday* | Q10: when the money goes |
| GA4 before/after | *Conversion held up after the threshold rose* | Q12: no sign that the higher threshold scared buyers off |

The footnote states that before/after is descriptive and doesn't prove causation.

### Page 6: Fulfilment, returns and operations (Q9, Q11)

**Scorecards:** Fulfilment Cost / Order $16.08 · Fulfilment cost % of net sales 15.1% · Reship Rate 0.8% · Refund Rate 4.3%.

| Chart | Title | What it shows (all-time figures) |
|---|---|---|
| Cost / order by month and vendor | *The mid-2024 switch from FulfillRight to Parcelwise kept cost per order level* | Q11: the warehouse change didn't move unit cost much |
| Cost / order by weight band | *Cost per order rises with parcel weight* | Q11: cost rises with weight ($12.38 for 0–1 lb) |
| Cost components, peak vs off-peak | *Peak season barely changes cost per shipment; postage is the biggest part* | Q11: about $16.5 vs $16 |
| Cost / order by country | *International orders cost much more to ship than US orders* | Q11: CA and AU are about the same as GB |
| Top 10 products by refunded $ | *Bedding items top the refund list* | Q9: top row is a Bedding item with $28,487.52 refunded, a 6.85% rate |
| Refund rate by category | *Bedding has the highest refund rate of any category* | Q9: the other categories sit at about 3–3.7% |
| Refund reasons by category (100%) | *Refund reasons are spread evenly in every category, so no single reason stands out* | Q9: Bedding's problem is volume, not one dominant reason |

Product and category refund figures are estimates. Partial refunds don't name the item, so refunds are spread across an order's lines in proportion to line value. The footnote says so.

---

## 6. Formatting choices, and why

The aim is that a busy owner gets the main point from each chart in five seconds.

1. **Takeaway titles instead of labels.** A title like "Net Sales by category" makes the reader work out the point. "Bedding's refund rate is about double every other category's" gives the point and lets the chart prove it. Titles are 14px (larger than axis text) so they are read first. A few long ones are 12px to fit on one line.
2. **No figures in titles.** Looker Studio titles are fixed text and can't show live values. A title such as "Refunds ($348K) cut the most" would be wrong as soon as someone picks a date range. So titles state the pattern in words, and the numbers live in the scorecards, tooltips and data labels, which do update with filters. Exceptions: policy values that don't depend on the data (the $75 and $85 thresholds), names (WELCOME10, GA4) and fixed history ("every month of 2024 and 2025").
3. **One accent colour, the rest muted.** On page 1, New customers are grey and Returning customers are blue, because the story is the growing returning share. Elsewhere single-measure charts use one blue, so colour never suggests a difference that isn't there.
4. **Heatmaps on tables.** Pivot and channel tables shade cells by value, so the best month, busiest hour or best-converting channel stands out without reading every number.
5. **Sorted bars.** Bar charts are sorted largest first (weight band, country, refund rate), so the ranking can be read straight down.
6. **100% stacks for mix questions.** "What share of each group…" is answered with 100% stacked bars, so groups of very different sizes can be compared fairly.
7. **Footnotes for definitions and caveats.** Each page ends with a short note on filters, definitions and limits (estimated refunds, the GA4 gap, before/after not proving causation), so the charts stay clean but nothing is hidden.

**Not done, and why:** Looker Studio can't draw a reference line on a dimension axis, such as the $75 and $85 marks on the histogram's bucket axis. The threshold values sit in that chart's title and legend instead.

**Colour by category:** the page 4 bubbles are coloured by category (Style › Bubble color = `category`), as the plan asked.

---

## 7. Keeping it current

1. Re-run `notebooks/01_clean_and_model.ipynb` and confirm "All reconciliation checks passed".
2. In each Looker Studio data source, replace the uploaded files with the new CSVs (split any file larger than about 10 MB).
3. Re-check that each title's claim still holds (for example that Bedding still has the highest refund rate), and refresh the all-time figures in section 5 of this document.
