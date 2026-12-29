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

## Findings

Findings will be added once the dashboard is built. Every figure will cite the notebook or dashboard page that produced it.
