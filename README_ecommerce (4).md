# E-commerce Sales and Refunds Analysis

An Excel analysis of e-commerce transaction data. The project covers data cleaning, pivot tables, an interactive dashboard and a short list of findings.

![Dashboard](images/dashboard.png)

## Dataset
- 48,000 events (rows) and 44 columns after cleaning
- 4,000 customers, 101 products and 10 countries

## Tools
Microsoft Excel: Power Query, PivotTables, PivotCharts, slicers and a date timeline.

## Workbook structure
| Sheet | Content |
|---|---|
| Denormalized after cleaning | Cleaned dataset (Excel table) |
| pivot table | Pivot tables behind the charts |
| Dashboard | 9 charts with slicers (Channel, Billing_Cycle, Is_Refunded, Refund_Reason, Country) and a date timeline |
| insights | Findings and recommendations |

## Key insights

**Overview**
- Total revenue is $31.8M from 4,000 customers, 101 products and 10 countries, with an average of $663 per event.
- Monthly revenue is stable at about $1.7-1.9M.

**Geography and channels**
- The US, UK and Canada generate about 53% of revenue (27%, 16% and 10%), so growth depends heavily on a few markets.
- The Website is the top channel at 45% of revenue, while the other four channels each contribute 10-20%.

**Customers**
- Consumers make up 64% of revenue, while Enterprise is only 3% (113 customers), which is an untapped opportunity.
- Customers aged 25-44 generate about 63% of revenue.
- Credit card is the most used payment method (55% of events), followed by invoice (25%).

**Products**
- The top 10 products generate about 30% of revenue, led by Microsoft 365 Business Standard Annual ($1.63M), nearly double the second product.
- Annual subscriptions drive 88% of revenue, so renewal retention is critical.

**Discounts**
- 35% of events used a discount code, costing about $1.26M (around 4% of revenue).
- Discounts did not increase basket size, but revenue per event is about 10% lower ($620 vs $687).
- Deep-discount codes such as EDU20, SALE15 and BFCM20 perform weakest.

**Refunds**
- The refund rate is 2.1% (about $636K), spread evenly across products and channels.
- About 77% of refunds come from avoidable causes (billing errors, accidental or duplicate orders). These are process issues that better checkout and billing controls can reduce.
- Service dissatisfaction accounts for the remaining 23%.

## Recommendations
- Grow the Enterprise segment and reduce dependence on the Website channel and the US market.
- Cut or consolidate low-performing discount codes.
- Improve billing and checkout to reduce refunds.

## Files
- `ecommerce_analysis.xlsx` - the full workbook. Download it and open it in Excel to use the slicers and the timeline (GitHub does not render Excel dashboards).
