# Marketing Funnel & Sales Performance Analysis — UK Online Retail

---

## Why I did this project

After doing the RFM segmentation on this dataset, I realized I had barely scratched the surface. The data had timestamps, countries, product info — enough to answer a bunch of other business questions. So I decided to go deeper and look at it from a sales performance angle.

The main questions I wanted to answer:
- Where do customers drop off in the purchase journey?
- Which countries are actually driving revenue vs just volume?
- When do people buy most — which days, which hours?
- How bad is the cancellation problem and where is it coming from?

---

## Tools used

- SQL for all analysis
- Excel for the dashboard and charts

---

## Dataset

Same UK Online Retail dataset — 541,909 transactions, Dec 2010 to Dec 2011. Since this is a real transactional dataset, I had to reconstruct funnel stages from what the data actually contains.

---

## How I built the funnel

The dataset doesn't have explicit "add to cart" or "checkout" events. So I had to think about what each stage actually means with this data:

| Stage | How I defined it |
|---|---|
| Unique Visitors | All unique CustomerIDs in the dataset |
| Added to Cart | Customers with 2+ line items in a single invoice |
| Initiated Checkout | Customers with a valid CustomerID (registered, not guest) |
| Completed Purchase | Customers with at least one non-cancelled order |
| Repeat Purchase | Customers with 2 or more distinct orders |

This isn't perfect — real funnel data would have clickstream events — but it's a reasonable proxy from transactional data and that's something I'd flag in an actual business context too.

### Funnel results

| Stage | Customers | Drop-off |
|---|---|---|
| Unique Visitors | 4,372 | — |
| Added to Cart | 4,258 | ▼ 114 (2.6%) |
| Initiated Checkout | 4,372 | — |
| Completed Purchase | 4,339 | ▼ 33 (0.8%) |
| Repeat Purchase | 2,845 | ▼ 1,494 (34.4%) |

The biggest drop is at the repeat purchase stage — over a third of customers never came back for a second order. That's the most interesting finding to me and probably where a retention strategy would have the most impact.

---

## Other analyses

### Revenue by country
UK dominates (which makes sense since it's a UK retailer) but Netherlands and EIRE punch above their weight in terms of average order value.

### Day and hour analysis
Thursday is the busiest day by orders. Peak hours are 10AM–3PM which makes sense for a B2B gift supplier — most orders are probably being placed by office staff during work hours.

### Cancellation rates
Overall rate is about 1.7% which isn't bad. A few smaller countries have very high cancellation rates but with low order volumes so it's hard to read too much into it.

---

## What's in the Excel file

5 sheets:
- Funnel Dashboard — KPI cards, funnel table, monthly revenue trend chart
- Country & Product — revenue by country with bar chart, top 20 products
- Customer Behaviour — new vs returning by month, orders by day and by hour
- Cancellation Analysis — cancellation rates by country with highlights
- SQL Queries — all 5 SQL steps documented

---

## Part of a larger case study

This is the second analysis I did on this dataset. The first was an RFM customer segmentation — check that out here: https://github.com/manya211205/rfm-customer-segmentation

---

## Author

Manya Pahwa
manyapahwa21@gmail.com
