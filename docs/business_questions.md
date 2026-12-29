# Business questions

The owner of Emberlane Home Co. wants to **scale the business further**. Scaling decisions need a clear picture of how the business performs today, so this repository answers the first 12 questions. All of them are descriptive or diagnostic, which makes them a good fit for a dashboard.

## Tier 1: Business health (dashboard)

| # | Question | Main sources |
|---|---|---|
| 1 | How are revenue, orders and average order value trending by month, and how does each month compare with the same month last year? | orders, refunds, fx |
| 2 | How much revenue do we keep after discounts, refunds and cancellations? | orders, refunds |
| 3 | How big are the seasonal peaks (Black Friday to Cyber Monday, December, Mother's Day, the summer sale), and is each one bigger than last year's? | orders |
| 4 | What share of revenue comes from new vs returning customers, and how is the mix shifting? | orders, customers |
| 5 | Which markets (US, Canada, UK, Australia) and US states bring in the most revenue? | orders, fx |
| 6 | How many people visit the site, and how many of them buy? | GA4 |

## Tier 2: Customers and products (diagnostic)

| # | Question | Main sources |
|---|---|---|
| 7 | Which products and categories drive revenue, and which drive gross margin? | line items, products |
| 8 | Which products bring in first-time buyers, and which bring people back? | line items, orders |
| 9 | Which products and categories get refunded most, and why? | refunds, line items |
| 10 | How much do discounts cost, and which codes lead to orders we wouldn't otherwise get? | orders |
| 11 | What does it cost to fulfil an order, by country, weight and season, and did switching warehouses (June 2024) change it? | 3PL invoices, orders |
| 12 | Is the free-shipping threshold working, and did raising it from $75 to $85 change order values? | orders |

## Covered in the follow-up repositories

| Part | Focus | Questions |
|---|---|---|
| 2 | Marketing efficiency: CAC by channel, platform over-attribution, diminishing returns, influencer and pop-up value | Q13–19 |
| 3 | Customer value: repeat rates, cohort retention, historical and predictive LTV | Q20–25 |
| 4 | Scaling decisions: LTV:CAC, payback, incrementality tests, budget allocation, international expansion | Q26–33 |
