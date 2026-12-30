<h1 align="center">Emberlane Home Co.: Shopify Sales Performance Dashboard</h1>

<p align="center">
<img src="reports/figures/page1_executive_overview.png" width="1000" alt="Emberlane Home Co. Looker Studio dashboard: executive overview page">
</p>

<p align="center">
<b>A six-page Looker Studio dashboard for a direct-to-consumer home-goods brand on Shopify ($7.81M net revenue, 81.7K orders, Dec 2022 – Nov 2026). It shows that growth rests on returning customers and the US market, that refunds are the biggest revenue leak, and that only 6.5% of site visits ever add to cart.</b>
</p>

<p align="center">
<code>Python</code> · <code>pandas</code> · <code>Jupyter</code> · <code>Looker Studio</code> · <code>Data cleaning</code> · <code>Identity resolution</code> · <code>Star-schema modelling</code> · <code>Insight-led dashboard design</code>
</p>

<p align="center">
<a href="https://datastudio.google.com/u/0/reporting/2b84a5da-b6d4-4675-a077-f1e0f1adc61c"><b>Open the live report →</b></a>
</p>

---

## In 30 seconds: question → insight → action

| Business question | What the data shows | Recommended action |
|---|---|---|
| How much revenue do we keep? | From about $8.63M of gross sales, **refunds take $348K**, more than discounts ($334K) or cancellations ($133K). | Start with Bedding, whose refund rate is roughly double every other category's. |
| Where does the site lose buyers? | The site converts 1.1% of 6.4M sessions, and **only 6.5% of sessions add to cart**, the biggest drop in the funnel. | Test product-page changes before buying more traffic. |
| Which products win customers? | **Candles** are the most common first purchase, and about 35% of those buyers order again within a year. | Lead acquisition campaigns with candles. |
| Are discounts paying off? | **WELCOME10 alone** brings 10,776 orders and costs $116,990. Orders with a code average $92.50, against $102.65 without. | Test a smaller or minimum-spend welcome offer. |
| Did raising the free-shipping threshold hurt? | After it rose from $75 to $85, **AOV went from $96.07 to $106.09** and conversion held (1.09% to 1.14%). | Keep the $85 threshold and keep monitoring it. |

---

## 1. The problem

> *"We sell candles, bedding and home goods on Shopify, mostly in the US. Our data is spread across Shopify, Google Analytics, two warehouses and a finance sheet, and the numbers never quite agree. Before we spend more to grow, we need one trusted view of how the business is doing, which customers and products drive it, and where money is leaking."*

The owner's biggest goal is to **scale the business**. This project is the first step: a dashboard that answers 12 questions about **business health** and **customers and products**. Later projects use the same data to work out what each new customer costs by channel (CAC) and what they are worth over time (LTV).

### Who the report is for

| Page | Built for | Questions it answers |
|---|---|---|
| 1. Executive overview | Owner / leadership | Are revenue, orders and AOV growing? How much revenue do we keep? How much comes from new vs returning customers? |
| 2. Seasonality and markets | Planning / marketing | How big are the seasonal peaks? Which countries and US states matter most? |
| 3. Traffic and conversion | Marketing / ecommerce | How many people visit, and how many buy? Which channels convert? |
| 4. Products and margin | Merchandising | Which products drive revenue and margin? Which bring in first-time buyers? |
| 5. Promotions and shipping | Marketing / finance | What do discounts cost? Is the free-shipping threshold working? |
| 6. Fulfilment and returns | Operations | What does it cost to fulfil an order? What gets refunded, and why? |

The full list of 12 questions and their data sources is in [docs/business_questions.md](docs/business_questions.md).

---

## 2. The data

| | |
|---|---|
| **Source** | Shopify, GA4, two 3PL warehouses, monthly FX rates and a finance sheet (a synthetic dataset; see the [disclaimer](#data-disclaimer)) |
| **Size** | 13 raw CSV exports: 83,767 order rows · 128,496 order lines · 65,404 customer rows · 4,188 refunds · 80,906 warehouse invoice rows · 58,649 GA4 rows |
| **Time range** | December 2022 – November 2026 (4 years) |
| **Markets** | US, Canada, UK and Australia, converted to USD and shown without sales tax |
| **After cleaning** | 83,228 orders (81,740 valid) · 127,940 order lines · 63,387 customers · 47 products |

The exports carry the kinds of problems real platform data has. Each fix is counted in `cleaning_log.csv`, which the notebook creates:

- **Duplicate customers were merged.** 1,832 accounts belonged to someone who already had one (1,455 by the same email, 377 by name, email and ZIP), and 3,217 guest checkouts were linked to an account by email. Without this, new-customer counts and the new vs returning split would be wrong.
- **Duplicates and junk rows were removed:** 499 duplicate orders, 511 duplicate order lines, 41 duplicate refunds, 415 warehouse invoices imported twice, and 37 test orders.
- **Formats were made consistent.** Money stored as text, timestamps in several formats and time zones, 3,171 malformed SKUs, and two warehouses with different layouts (order IDs, dates, ounces vs pounds) were all brought to one standard.
- **Money was put on one basis.** UK and Australian prices include VAT/GST, so the tax was removed; refunds were put on the same ex-tax, ex-shipping basis; product costs follow the cost history in force on each order date.
- **The tables were reconciled** with each other before anything was loaded into Looker Studio, and the dashboard's yearly totals match the notebook's.

Column definitions and business rules are in the [data dictionary](docs/data_dictionary.md).

---

## 3. Approach

```
Raw exports → Clean → Resolve customer identities → Convert to USD ex-tax → Model (star schema) → Reconcile → Looker Studio
```

| Step | What was done | Where |
|---|---|---|
| Clean and model | Clean every export, merge duplicate customers, convert currencies, build fact and dimension tables, and check that they agree | [`01_clean_and_model.ipynb`](notebooks/01_clean_and_model.ipynb) |
| Plan the dashboard | One page per group of questions; every chart, metric and formula written down before building | [`looker_studio_plan_tier1-2.md`](docs/looker_studio_plan_tier1-2.md) |
| Build the dashboard | Six Looker Studio pages built on the processed tables, with chart titles that state the takeaway | [Live report](https://datastudio.google.com/u/0/reporting/2b84a5da-b6d4-4675-a077-f1e0f1adc61c) |

**Tools:** Python · pandas · NumPy · Jupyter · Looker Studio · Git/GitHub

---

## 4. Results

All figures are all-time readings from the dashboard (December 2022 to November 2026, valid orders only, no date range selected).

### Business health

1. **The business is growing steadily.** Net revenue is $7.81M from 81.7K orders, at an AOV of $99.84. Every month of 2024 and 2025 beat the same month a year earlier; 2025 brought $2.49M against $1.92M in 2024. *(Page 1)*
2. **Refunds are the biggest leak.** From about $8.63M of gross sales, refunds take $348K, discounts $334K and cancellations $133K. *(Page 1)*
3. **The holiday peak brings more orders, not bigger baskets.** The peak delivers 12.9% of revenue, but AOV on Black Friday-Cyber Monday days ($100.21) is about the same as on regular days ($100.55). *(Page 2)*
4. **Returning customers matter more each year.** They bring 40.9% of revenue overall, and their share keeps rising. *(Page 1)*
5. **The US is almost the whole business.** It brings $6.90M of the $7.81M. California ($870K) and Texas ($664K) are the top states. *(Page 2)*
6. **The funnel leaks on product pages.** The site converts 1.1% of 6.4M sessions. Only 6.5% of sessions add to cart, the biggest drop in the funnel. Email/SMS converts at 3.19%, Paid Search at 1.16% and Organic Social at 0.75%. *(Page 3)*

### Customers and products

7. **Margins are healthy where it counts.** Gross margin is 66.0%, and the best sellers sit at about 70%. No big seller is a low-margin trap. Candles are the largest category. *(Page 4)*
8. **Candles bring customers in.** They are the most common first purchase, and about 35% of those buyers order again within a year. *(Page 4)*
9. **Bedding has a refund problem.** Its refund rate (about 6.8%) is roughly double every other category's (about 3–3.7%). The refund reasons are spread evenly, so no single cause stands out. *(Page 6)*
10. **One code dominates discounting.** 27.7% of orders use a code. WELCOME10 alone brings 10,776 orders and costs $116,990. Orders with a code average $92.50, against $102.65 without. *(Page 5)*
11. **Fulfilment costs about $16 an order.** That is 15.1% of net sales. The mid-2024 switch from FulfillRight to Parcelwise kept cost per order level. International orders cost about twice as much (GB $29.22 against US $14.09). *(Page 6)*
12. **The higher free-shipping threshold raised AOV without hurting conversion.** Most US orders are $35–45, well below either threshold. After it rose from $75 to $85, AOV went from $96.07 to $106.09, the free-shipping share barely moved (38.2% to 37.5%) and conversion held (1.09% to 1.14%). This is a before/after comparison, not proof of cause. *(Page 5)*

### The dashboard, page by page

Page 1 is the cover image at the top. Click a page to open its screenshot.

<details>
<summary><b>Page 2: Seasonality and markets</b></summary>
<p align="center"><img src="reports/figures/page2_seasonality_markets.png" width="900" alt="Seasonality and markets page"></p>
</details>

<details>
<summary><b>Page 3: Traffic and conversion</b></summary>
<p align="center"><img src="reports/figures/page3_traffic_conversion.png" width="900" alt="Traffic and conversion page"></p>
</details>

<details>
<summary><b>Page 4: Products and margin</b></summary>
<p align="center"><img src="reports/figures/page4_products_margin.png" width="900" alt="Products and margin page"></p>
</details>

<details>
<summary><b>Page 5: Promotions and shipping</b></summary>
<p align="center"><img src="reports/figures/page5_promotions_shipping.png" width="900" alt="Promotions and shipping page"></p>
</details>

<details>
<summary><b>Page 6: Fulfilment and returns</b></summary>
<p align="center"><img src="reports/figures/page6_fulfilment_returns.png" width="900" alt="Fulfilment and returns page"></p>
</details>

---

## 5. Recommendations

1. **Fix the product page before buying more traffic.** Only 6.5% of sessions add to cart. Test photos, reviews, delivery promises and price presentation on the best sellers first.
2. **Find out why Bedding gets refunded.** Its refund rate is about double every other category's and no single reason stands out, so read the refund notes and check sizing, fabric descriptions and photos against what arrives.
3. **Lead acquisition with candles.** They are the most common first purchase, and about a third of those buyers come back within a year.
4. **Review the WELCOME10 code.** It is the single biggest discount cost, and orders with a code are smaller. Test a smaller discount or a minimum spend.
5. **Keep the $85 free-shipping threshold** and keep watching AOV and conversion, since a before/after comparison does not prove cause.
6. **Grow the Email/SMS list.** It converts nearly three times as well as Paid Search, which makes it a strong channel for bringing customers back.
7. **Plan the holiday peak around order volume.** Customers order more often, not in bigger baskets, so stock and warehouse capacity matter more than upsell offers.
8. **Price international shipping to cover its cost.** UK orders cost about twice as much to fulfil as US orders.

### Limitations

- **Before/after is not cause and effect.** The free-shipping result could also reflect seasonality or other changes made at the same time.
- **Marketing spend is not used here.** What each channel costs per new customer is the subject of the next project.
- **Synthetic dataset.** The figures demonstrate the method and its business use, not results for a real store.

---

## 6. How to run

**Requirements:** Python 3.10+, and a Google account to rebuild the dashboard in Looker Studio.

```bash
git clone https://github.com/Votien-Inc/emberlane-shopify-sales-analytics.git
cd emberlane-shopify-sales-analytics
python -m venv .venv
.venv\Scripts\activate          # Windows  (macOS/Linux: source .venv/bin/activate)
pip install -r requirements.txt
jupyter lab                      # then run notebooks/01_clean_and_model.ipynb top to bottom
```

1. The notebook uses paths relative to `notebooks/`, so open it from inside the repository. Running it rebuilds `data/processed/`.
2. To rebuild the dashboard, upload the tables in `data/processed/` to Looker Studio and follow [docs/looker_studio_plan_tier1-2.md](docs/looker_studio_plan_tier1-2.md).
3. Just want to look? Open the [live report](https://datastudio.google.com/u/0/reporting/2b84a5da-b6d4-4675-a077-f1e0f1adc61c), or see all six pages in [`reports/figures/`](reports/figures/).

### Repository structure

```
emberlane-shopify-sales-analytics/
├── data/
│   ├── raw/            # 13 source exports (Shopify, GA4, 3PLs, FX, finance, ad platforms)
│   └── processed/      # Cleaned, modelled tables for Looker Studio (created by the notebook, not committed)
├── notebooks/
│   └── 01_clean_and_model.ipynb
├── docs/
│   ├── business_questions.md
│   ├── data_dictionary.md
│   └── looker_studio_plan_tier1-2.md
├── reports/
│   └── figures/        # Dashboard page screenshots
├── requirements.txt
└── README.md
```

---

### Data disclaimer

This project uses a **synthetic dataset**. Emberlane Home Co., its customers and its transactions are not real and do not represent any actual business. All names, emails and phone numbers are made up. The data was built to behave like real platform exports, including their data-quality problems. Figures are in US dollars (USD), excluding sales tax.

---

I can do the same for your business: *clean up your Shopify, analytics and warehouse exports, build a Looker Studio dashboard your team trusts, and show you where your revenue grows and where it leaks.*

Invite to work on [Upwork](https://www.upwork.com/freelancers/uv23o9) · Reach out on [LinkedIn](https://www.linkedin.com/in/vince-okumu23/) · Or send me an email at vinny.otieno23@gmail.com

**Vincent Okumu** · Data Analyst / BI Developer

*Open to freelance Looker Studio, Python and e-commerce analytics work.*
