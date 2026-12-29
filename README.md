# Emberlane Home Co.: sales, CAC and LTV analytics

This is an end-to-end analytics project for a direct-to-consumer home-goods brand on Shopify. It runs from 13 messy source exports to a Looker Studio dashboard, and then to customer acquisition cost (CAC) and lifetime value (LTV) analysis in Python. The aim is to answer one business need: **how can the store scale profitably?**

> **Data note:** Emberlane Home Co. is a fictional brand. The data is synthetic and covers December 2022 to November 2026. It was built to behave like real Shopify, ad-platform, GA4 and 3PL exports, including their data-quality problems. All people, emails and phone numbers are made up.

## Business questions

33 questions in five tiers, from monitoring to scaling decisions. The full list is in [docs/business_questions.md](docs/business_questions.md).

1. **Business health:** revenue, orders, seasonality, markets, traffic and conversion.
2. **Customers and products:** margin by product, gateway products, discounts, shipping policy, fulfilment cost and refunds.
3. **Marketing efficiency:** CAC by channel, platform over-attribution, and diminishing returns.
4. **Customer value:** retention, cohort LTV on contribution margin, and predictive LTV.
5. **Scaling decisions:** LTV:CAC, payback, incrementality and budget allocation.

## Repository structure

```
emberlane-sales-analytics/
├── data/
│   ├── raw/            # 13 source exports (Shopify, Meta, Google Ads, TikTok, GA4, 3PLs, finance)
│   └── processed/      # cleaned, modelled tables for Looker Studio and analysis (generated)
├── notebooks/
│   └── 01_clean_and_model.ipynb
├── docs/
│   ├── business_questions.md
│   ├── data_dictionary.md
│   └── looker_studio_plan_tier1-2.md
├── reports/
│   └── figures/        # exported charts and dashboard screenshots
├── requirements.txt
└── README.md
```

## Notebooks

| Notebook | Purpose | Outputs | Status |
|---|---|---|---|
| `01_clean_and_model.ipynb` | Clean all Shopify, 3PL, FX and GA4 exports, resolve customer identity, convert to USD ex-tax, and build the star schema | `data/processed/*.csv`, including `cleaning_log.csv` | Done |
| `02_acquisition_and_cac.ipynb` | Clean ad-platform and cost exports, attribute order channels, compute CAC (Tier 3) | | Planned |
| `03_retention_and_ltv.ipynb` | Cohorts, historical and predictive LTV on contribution margin (Tier 4) | | Planned |
| `04_scaling_decisions.ipynb` | LTV:CAC, payback, incrementality, budget scenarios (Tier 5) | | Planned |

## Dashboard

The report is built in Looker Studio from the tables in `data/processed/`. The page-by-page design is in [docs/looker_studio_plan_tier1-2.md](docs/looker_studio_plan_tier1-2.md). Screenshots will go in `reports/figures/`.

## How to run

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows  (macOS/Linux: source .venv/bin/activate)
pip install -r requirements.txt
jupyter lab                      # then run notebooks/01_clean_and_model.ipynb top to bottom
```

The notebooks use paths relative to `notebooks/`, so open them from inside the repository. The processed tables are not committed. Running notebook 01 rebuilds them.

## Findings

Findings will be added as each notebook is completed. Every figure will cite the notebook that produced it.
