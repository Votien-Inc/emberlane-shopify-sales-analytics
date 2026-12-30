# Emberlane Home Co.: Shopify sales performance dashboard

This is an end-to-end analytics project for a direct-to-consumer home-goods brand on Shopify. It goes from messy Shopify, GA4, 3PL and finance exports to clean, modelled tables and a Looker Studio dashboard. The dashboard answers 12 business questions about **business health** and **customers and products**.

> **Data note:** Emberlane Home Co. is a fictional brand. The data is synthetic and covers December 2022 to November 2026. It was built to behave like real platform exports, including their data-quality problems. All people, emails and phone numbers are made up.

## Project series

The owner's goal is to **scale the business**. That goal is split into four projects, each in its own repository:

| Part | Focus | Questions |
|---|---|---|
| **1 (this repo)** | Sales performance dashboard: business health, customers and products | Q1–12 |
| 2 | Marketing efficiency: customer acquisition cost (CAC) by channel | Q13–19 |
| 3 | Customer value: retention and lifetime value (LTV) | Q20–25 |
| 4 | Scaling decisions: LTV:CAC, payback, incrementality and budget allocation | Q26–33 |

## Business questions (this repo)

**Business health**
1. How are revenue, orders and average order value trending, compared with last year?
2. How much revenue do we keep after discounts, refunds and cancellations?
3. How big are the seasonal peaks, and is each one bigger than last year's?
4. What share of revenue comes from new vs returning customers?
5. Which markets and US states bring in the most revenue?
6. How many people visit the site, and how many of them buy?

**Customers and products**

7. Which products and categories drive revenue, and which drive gross margin?
8. Which products bring in first-time buyers, and which bring people back?
9. Which products and categories get refunded most, and why?
10. How much do discounts cost, and which codes lead to orders?
11. What does it cost to fulfil an order, and did switching warehouses change it?
12. Is the free-shipping threshold working?

The full wording and data sources are in [docs/business_questions.md](docs/business_questions.md).

## Repository structure

```
├── data/
│   ├── raw/            # source exports (Shopify, GA4, 3PLs, FX, finance)
│   └── processed/      # cleaned, modelled tables for Looker Studio (generated, not committed)
├── notebooks/
│   └── 01_clean_and_model.ipynb
├── docs/
│   ├── business_questions.md
│   ├── data_dictionary.md
│   └── looker_studio_plan_tier1-2.md
├── reports/
│   └── figures/        # dashboard screenshots and exported charts
├── requirements.txt
└── README.md
```

## Workflow

| Step | What | Output |
|---|---|---|
| 1. Clean and model | `notebooks/01_clean_and_model.ipynb`: clean every export, merge duplicate customer records, convert to USD ex-tax, build the star schema, and reconcile the tables | `data/processed/*.csv`, including `cleaning_log.csv` |
| 2. Dashboard | Six Looker Studio pages built from `data/processed/`, following [docs/looker_studio_plan_tier1-2.md](docs/looker_studio_plan_tier1-2.md) | Report link and screenshots in `reports/figures/` |

## How to run

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows  (macOS/Linux: source .venv/bin/activate)
pip install -r requirements.txt
jupyter lab                      # then run notebooks/01_clean_and_model.ipynb top to bottom
```

The notebook uses paths relative to `notebooks/`, so open it from inside the repository. Running it rebuilds `data/processed/`.

## Dashboard

**Live report:** [Emberlane Home Co. – Sales performance](https://datastudio.google.com/u/0/reporting/2b84a5da-b6d4-4675-a077-f1e0f1adc61c) (Looker Studio, six pages). How it was built, and why each chart looks the way it does, is in [docs/dashboard_walkthrough.md](docs/dashboard_walkthrough.md).

![Page 1: Executive overview](reports/figures/page1_executive_overview.png)

| Page | Answers | Screenshot |
|---|---|---|
| 1. Executive overview | Q1, Q2, Q4 | [page1_executive_overview.png](reports/figures/page1_executive_overview.png) |
| 2. Seasonality and markets | Q3, Q5 | [page2_seasonality_markets.png](reports/figures/page2_seasonality_markets.png) |
| 3. Traffic and conversion | Q6 | [page3_traffic_conversion.png](reports/figures/page3_traffic_conversion.png) |
| 4. Products and margin | Q7, Q8 | [page4_products_margin.png](reports/figures/page4_products_margin.png) |
| 5. Promotions and shipping | Q10, Q12 | [page5_promotions_shipping.png](reports/figures/page5_promotions_shipping.png) |
| 6. Fulfilment and returns | Q9, Q11 | [page6_fulfilment_returns.png](reports/figures/page6_fulfilment_returns.png) |

## Findings

All figures are all-time readings from the dashboard (December 2022 to November 2026, valid orders only, no date range selected). The page and question each one answers are in brackets.

**Business health**

1. **The business is growing steadily.** Net revenue is $7.81M from 81.7K orders, at an AOV of $99.84. Every month of 2024 and 2025 beat the same month a year earlier; 2025 brought $2.49M against $1.92M in 2024. *(Page 1, Q1)*
2. **Refunds are the biggest leak.** From about $8.63M of gross sales, refunds take $348K, discounts $334K and cancellations $133K. *(Page 1, Q2)*
3. **The holiday peak brings more orders, not bigger baskets.** The peak delivers 12.9% of revenue, but AOV on Black Friday-Cyber Monday days ($100.21) is about the same as on regular days ($100.55). *(Page 2, Q3)*
4. **Returning customers matter more each year.** They bring 40.9% of revenue overall, and their share keeps rising. *(Page 1, Q4)*
5. **The US is almost the whole business.** It brings $6.90M of the $7.81M. California ($870K) and Texas ($664K) are the top states. *(Page 2, Q5)*
6. **The funnel leaks on product pages.** The site converts 1.1% of 6.4M sessions. Only 6.5% of sessions add to cart, the biggest drop in the funnel. Email/SMS converts at 3.19%, Paid Search at 1.16% and Organic Social at 0.75%. *(Page 3, Q6)*

**Customers and products**

7. **Margins are healthy where it counts.** Gross margin is 66.0%, and the best sellers sit at about 70%. No big seller is a low-margin trap. Candles are the largest category. *(Page 4, Q7)*
8. **Candles bring customers in.** They are the most common first purchase, and about 35% of those buyers order again within a year. *(Page 4, Q8)*
9. **Bedding has a refund problem.** Its refund rate (about 6.8%) is roughly double every other category's (about 3–3.7%). The refund reasons are spread evenly, so no single cause stands out. *(Page 6, Q9)*
10. **One code dominates discounting.** 27.7% of orders use a code. WELCOME10 alone brings 10,776 orders and costs $116,990. Orders with a code average $92.50, against $102.65 without. *(Page 5, Q10)*
11. **Fulfilment costs about $16 an order.** That is 15.1% of net sales. The mid-2024 switch from FulfillRight to Parcelwise kept cost per order level. International orders cost about twice as much (GB $29.22 against US $14.09). *(Page 6, Q11)*
12. **The higher free-shipping threshold raised AOV without hurting conversion.** Most US orders are $35–45, well below either threshold. After it rose from $75 to $85, AOV went from $96.07 to $106.09, the free-shipping share barely moved (38.2% to 37.5%) and conversion held (1.09% to 1.14%). This is a before/after comparison, not proof of cause. *(Page 5, Q12)*

**What this means for scaling.** Growth so far rests on returning customers and a strong US base. The next questions are what each new customer costs by channel (Part 2) and what they are worth over time (Part 3).
