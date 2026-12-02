# Amazon India Sales Dashboard

## Overview

An Excel dashboard for exploring the supplied Amazon India order dataset by year. The **Dashboard** sheet combines KPI cards, monthly sales and profit trends, category, order-status, payment, fulfillment, product, and shipping-state views. The year filter is an interactive dropdown; changing it updates the KPIs, charts, and top-10 rankings.

## Dataset

- Source: **data/Amazon_Sales_Data_India.xlsx** (included as supplied, unchanged)
- Records: 10,000 order rows and 13 original fields
- Date coverage: 2024-01-01 to 2026-08-30
- Unique order IDs: 10,000
- Sales/profit values are in Indian rupees (INR); chart values use ₹ crore (₹1 crore = ₹10,000,000)

## Data preparation

- The original rows and all 13 source fields are preserved in the included source file and copied into the workbook's **Data** sheet.
- No rows were removed. The source has 0 duplicate order IDs.
- The workbook Data sheet adds **Year_Helper** and **Month_Helper** columns derived from the source's ISO date text so the year filter and month grouping can calculate.
- Amounts are not converted to another currency. Dates are kept as supplied; 2026 contains data only through 2026-08-30.
- Values for returned and cancelled orders are reported as supplied. No refund, recovery, or reversal fields are present.

## KPI definitions

| KPI | Definition |
|---|---|
| Recorded sales | Sum of **Total_Sales_INR** for the selected view |
| Recorded profit | Sum of **Profit_INR** for the selected view; not adjusted for returns/cancellations |
| Orders | Count of **Order_ID** rows. IDs are unique in this file. |
| Units | Sum of **Quantity** |
| Average order value | Recorded sales ÷ orders |
| Recorded profit margin | Recorded profit ÷ recorded sales |
| Return rate | Orders with **Order_Status = Returned** ÷ orders |
| Cancellation rate | Orders with **Order_Status = Cancelled** ÷ orders |

## Dashboard preview

![Amazon India dashboard preview](screenshots/dashboard.png)

## Key findings

1. The file records **₹15.58 Cr** in sales and **₹3.32 Cr** in profit across 10,000 orders. Average recorded sales are ₹15,578.99 per order, and recorded profit margin is 21.29%.
2. **Electronics & Mobiles** is the largest category by recorded sales at ₹12.36 Cr (79.32% of total sales). Its recorded profit is ₹2.63 Cr.
3. 485 orders are marked Returned (4.85%), and 500 are marked Cancelled (5.00%).
4. **Maharashtra** leads shipping states by recorded sales at ₹2.96 Cr (18.97% of total sales).
5. The 10 highest-selling products over the full dataset account for 90.85% of recorded sales. The dashboard recalculates the product ranking for the selected year.

## Recommendations

1. Review returned and cancelled orders by category, product, state, payment method, and fulfillment path; investigate the segments with the highest rates before changing policy.
2. Protect profit as sales grow in the leading category by reviewing category-level profit and margin alongside sales, rather than prioritizing revenue alone.
3. Compare payment and fulfillment patterns across years, then validate operational changes against returned/cancelled rates and recorded profit.

These findings and recommendations are a draft interpretation of the supplied data. Review and personalize them so you can explain the reasoning in your own words.

## How to use the dashboard

1. Open **dashboard/Amazon_India_Dashboard.xlsx** and start on the **Dashboard** sheet.
2. Change the **YEAR FILTER** dropdown in cell **C6** to **All**, **2024**, **2025**, or **2026**.
3. The KPI cards, charts, and top-10 product/state lists update for that view. In **All**, monthly charts compare the same calendar months across 2024, 2025, and 2026; 2026 is year-to-date.
4. Use the **Build** sheet to inspect formulas and rankings. The **Data** sheet contains the imported fields plus the two documented helper columns.

## Limitations

- This is an order dataset, not a refund ledger. Return/cancellation rates are counts; they cannot be translated into confirmed revenue loss or recovered value.
- Recorded profit is the source's supplied **Profit_INR** field. The workbook has no underlying cost breakdown with which to audit it.
- The 2026 period is partial, ending 2026-08-30. Compare it with full years cautiously.
- State performance uses **Ship_State**; it does not establish customer demand or delivery quality by itself.
- The year control is a formula-linked Excel dropdown filter; it is not a PivotTable slicer object.

## Files

- [Excel dashboard](dashboard/Amazon_India_Dashboard.xlsx)
- [Original source dataset](data/Amazon_Sales_Data_India.xlsx)
- [Full dashboard PNG](screenshots/dashboard.png)
- [One-page dashboard PDF](screenshots/dashboard.pdf)
