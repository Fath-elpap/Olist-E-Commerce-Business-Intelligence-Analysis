# Olist E-Commerce Business Intelligence Analysis

A Power BI solution that turns about 100,000 orders from Olist, the Brazilian e-commerce marketplace, into a seven-page decision pack: executive, sales, customer, operations, customer experience, seller performance and recommendations.

The question it answers: **where does the revenue come from, and where is it leaking?**

![Olist executive dashboard](images/olist-executive-dashboard.png)

## Key numbers

| Metric | Value |
| --- | --- |
| Orders | 99K |
| Customers | 96K |
| Total payment value | 16.0M |
| Product revenue | 13.59M |
| Average order value | 161 |
| Average review score | 4.1 / 5 |

## What the analysis found

1. **Almost every customer buys once.** 99K orders from 96K customers is roughly one order per customer. The growth constraint is repeat purchase, not acquisition, so the retention work matters more than the next campaign.
2. **About 15% of what customers pay is not product revenue.** Customers paid 16.0M and the product lines account for 13.59M. The gap is freight and other charges, which makes delivery cost a first-order commercial issue rather than an operations detail.
3. **Revenue is concentrated in the South-East.** Sao Paulo (SP) is the largest state by product revenue by a wide margin, followed by Rio de Janeiro (RJ), Minas Gerais (MG), Rio Grande do Sul (RS) and Parana (PR). Marketing and logistics capacity should follow that corridor.
4. **Payment is card or boleto, and nothing else.** Credit card 78.34%, boleto 17.92%, voucher 2.37%. Card processing cost is the lever that moves margin; voucher promotions are noise at this share.
5. **Satisfaction is bimodal.** The average of 4.1 hides the shape: 57.78% of reviews are five stars, while 11.42% are one or two. The tail is where the operational work is, and an average score would never show it.
6. **The pack ends with recommendations.** The last page states the actions implied by the numbers above, so the report stops at a decision rather than at a chart.

## Data

The public **Olist Brazilian E-Commerce** dataset: about 100,000 orders placed between 2016 and 2018, split across orders, order items, payments, reviews, customers, sellers, products, geolocation and product category translation.

Amounts are in the dataset's original currency (Brazilian reais), not converted.

## How it was built

- **Power Query** — imported the raw CSV files, typed dates and money columns, removed duplicate keys on orders and customers, and built the date table.
- **Data model** — star schema: order items as the fact table, with customer, seller, product, date and geography dimensions.
- **DAX** — measures for payment value, product revenue, order count, customer count, average order value and average review score, written so the same measures work across every page.
- **Report design** — one question per page, the number first and the breakdown second, with the recommendations page closing the pack.

## What is in this repository

- `images/olist-executive-dashboard.png` — the executive page.
- The Power BI file is not committed here; the dashboard is the deliverable.

## Tools

Power BI · Power Query · DAX · data modelling
