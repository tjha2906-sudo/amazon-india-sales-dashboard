# Amazon India Sales Dashboard

## Overview

**Student:** Tejaswi | **Tool used:** Microsoft Excel (.xlsx), with Codex assistance

This dashboard gives a non-technical sales manager one place to review Amazon India sales, profit, orders, and customer outcomes. It is designed to answer whether performance is changing over time and which categories, products, order statuses, payment methods, fulfillment paths, and states contribute to recorded results. The page includes monthly sales/profit charts, category and status summaries, payment and fulfillment sales/profit, top products, and state sales/profit/orders.

**Repository:** [amazon-india-sales-dashboard](https://github.com/tjha2906-sudo/amazon-india-sales-dashboard)

## Dataset

- Source: **data/Amazon_Sales_Data_India.xlsx** (included as supplied, unchanged)
- Records: 10,000 order rows and 13 original fields
- Date coverage: 2024-01-01 to 2026-08-30
- Unique order IDs: 10,000
- The dashboard brief asks for overall results, category/product performance, order outcomes, and payment/fulfillment/geographic performance.
- Sales/profit values are in Indian rupees (INR); chart values use ₹ crore (₹1 crore = ₹10,000,000)

## Data preparation

- The original rows and all 13 source fields are preserved in the included source file and copied into the workbook's **Data** sheet.
- Checked all 13 source fields: 0 blank cells total (Order_ID: 0; Order_Date: 0; Category: 0; Product: 0; Quantity: 0; Unit_Price_INR: 0; Discount_Pct: 0; Total_Sales_INR: 0; Profit_INR: 0; Payment_Method: 0; Fulfillment: 0; Order_Status: 0; Ship_State: 0). No rows were removed, and the source has 0 duplicate order IDs.
- Source numeric fields are Quantity, Unit_Price_INR, Discount_Pct, Total_Sales_INR, Profit_INR. Source text fields are Order_ID, Order_Date, Category, Product, Payment_Method, Fulfillment, Order_Status, Ship_State. **Order_Date** is ISO-formatted text in the supplied file and remains unchanged.
- The workbook Data sheet adds **Year** and **Month** fields derived from the ISO date text and a **Visible_Row** helper. The helper lets summary formulas recalculate when the Excel table slicer filters rows.
- Amounts are not converted to another currency. Dates are kept as supplied; 2026 contains data only through 2026-08-30.
- Returned and cancelled rows remain in the dataset and in recorded sales/profit totals because the source supplies those amounts and has no refund, recovery, or reversal fields. Return and cancellation rates are status counts, not confirmed revenue-loss rates.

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

1. Across 10,000 orders, recorded sales total **₹15.58 Cr** and recorded profit totals **₹3.32 Cr**. That works out to about ₹15,579 in sales per order and a 21.29% recorded profit margin.
2. **Electronics & Mobiles** brought in ₹12.36 Cr, or 79.32% of recorded sales, and ₹2.63 Cr in recorded profit. Sales are concentrated in this category, so its profit margin matters when considering more investment.
3. 485 orders were marked Returned (4.85%) and 500 were marked Cancelled (5.00%). Together, those statuses apply to 9.85% of orders. The dataset has no refund or recovery amounts, so these counts do not show how much money was lost.
4. **Maharashtra** had the highest recorded state sales at ₹2.96 Cr, about 18.97% of the total. Its sales lead is useful context, but profit and order outcomes should also be checked before drawing broader conclusions.
5. The ten top-selling products account for 90.85% of recorded sales. This means sales rely heavily on a short list of products, making their availability important.

## Recommendations

1. Break down returned and cancelled orders by category, product, state, payment method, and fulfillment path. Investigate the segments with the highest rates before changing any policy.
2. Before putting more investment into Electronics & Mobiles, compare its profit and margin with its large share of sales. This helps avoid making the decision on revenue alone.
3. Keep the most popular products available while testing alternatives. Compare sales and profit across years to see whether the product mix can become less concentrated.

These findings and recommendations were drafted with AI assistance from the project data. Review them before submitting, make sure you can explain each point, and edit any interpretation that does not match your own understanding.

## How to use the dashboard

1. Open **dashboard/Amazon_India_Dashboard.xlsx** and start on the **Dashboard** sheet.
2. Use the **Year** slicer near the top of the Dashboard sheet to select **2024**, **2025**, or **2026**. Use the slicer's clear-filter icon to return to all years; multiple selections are supported.
3. The KPI cards, charts, category, payment, fulfillment, state, and product summaries update from the rows visible after filtering. In all-years view, monthly charts compare the same calendar months across 2024, 2025, and 2026; 2026 is year-to-date.
4. Use the **Build** sheet to inspect formulas and rankings. The **Data** sheet contains the original fields plus the documented Year, Month, and Visible_Row helpers.

## Limitations

- This is an order dataset, not a refund ledger. Return/cancellation rates are counts; they cannot be translated into confirmed revenue loss or recovered value.
- Recorded profit is the source's supplied **Profit_INR** field. The workbook has no underlying cost breakdown with which to audit it.
- The 2026 period is partial, ending 2026-08-30. Compare it with full years cautiously.
- State performance uses **Ship_State**; it does not establish customer demand or delivery quality by itself.
- The Year slicer filters the Excel table on the Data sheet. Linked formulas use the Visible_Row helper to follow that filter.

## Files

- [Excel dashboard](dashboard/Amazon_India_Dashboard.xlsx)
- [Original source dataset](data/Amazon_Sales_Data_India.xlsx)
- [Full dashboard PNG](screenshots/dashboard.png)
- [One-page dashboard PDF](screenshots/dashboard.pdf)
