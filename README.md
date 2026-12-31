# Excel sales analysis

Analysis of 40 cleaned sales orders in Excel, using PivotTables and SUMIFS formulas to answer one question: how much revenue is confirmed, and where does it come from?

## Business question
Which categories generate the most completed revenue, and how much revenue is still pending or lost to refunds and cancellations?

## Data
- Source: `sales_clean_final.csv` from the data cleaning project (40 orders, January to March 2025)
- Synthetic practice data

## Method
1. Opened the cleaned data and kept it on its own tab, unchanged.
2. Created a PivotTable counting orders by status (Count of Order ID, with Status in Rows).
3. Created a second PivotTable summing revenue by category, using only Completed orders.
4. Used SUMIFS formulas to check each category total against the PivotTable.

## Revenue rule
Only Completed orders count as revenue. Pending orders are reported separately because they aren't confirmed. Refunded and Cancelled orders are excluded.

## Findings
- **Completed revenue is NGN 2,365,300** from 34 orders.
- **Electronics leads** with NGN 980,000, about 41% of completed revenue, followed by Travel at NGN 560,000.
- **NGN 806,000 is still pending** across 4 orders, including a NGN 450,000 laptop order (ORD-1023) and a NGN 320,000 Smart TV order (ORD-1014). Confirming these would raise revenue by about a third.

## Limitations
- The data is synthetic and covers only three months, so seasonal patterns can't be tested.
- The ORD-1012 amount was corrected from a negative value on an assumption, and the figures depend on that correction.
