# Part 1: Business Data Cleaning, Validation & Excel Reporting

## Problem Summary

This project cleans and validates order-level retail sales data exported from multiple internal systems. The final output includes a preserved raw workbook, cleaned workbook, data quality report, pivot summary workbook, screenshots, and a documented cleaning log.

## Dataset Description

- Source file: `data/raw_orders.xlsx`
- Cleaned file: `data/cleaned_orders.xlsx`
- Raw records: 932
- Final cleaned records after exact duplicate removal: 912
- Main fields include order details, customer details, location, product category, shipping details, discount, sales, cost, profit, payment status, and order status.

## Tools Used

- Microsoft Excel
- Excel formulas and workbook-based validation logic
- PowerShell Excel automation for repeatable workbook creation and report export

## Cleaning Steps Performed

- Preserved the original raw dataset without editing it.
- Cleaned text fields including customer, segment, region, state, city, category, sub-category, ship mode, payment status, and order status.
- Standardized date fields and calculated shipping delay days.
- Removed exact duplicate rows.
- Flagged duplicate order IDs for review.
- Standardized discount values and calculated sales, profit, and profit margin.
- Added final data quality flags and quality notes.

## Business Rules Applied

- Missing region and ship mode values were filled as `Unknown`.
- Missing discounts were treated as 0 only when other sales fields were valid.
- Discounts below 0% or above 50% were flagged as invalid.
- Cancelled orders and failed payments were excluded from completed sales summaries.
- Refunded orders were summarized separately.
- Ship dates earlier than order dates were flagged as invalid.

## Data Quality Summary

- Exact duplicate rows found and removed: 20
- Duplicate order IDs found: 12
- Missing region values: 25
- Missing ship mode values: 21
- Invalid discounts: 30
- Missing discounts converted to 0: 18
- Missing or unrecognized dates: 292
- Ship dates before order dates: 75
- Sales mismatches: 64
- Profit mismatches: 64
- Clean records: 315
- Warning records: 205
- Invalid records: 392

## Pivot Reports Created

- Sales and profit by region
- Sales and profit by category and sub-category
- Order count by ship mode
- Profit margin by customer segment
- Refunded, cancelled, and failed orders by region
- Monthly sales trend

At least two summaries are sorted: sales/profit by region and category/sub-category sales.

## Key Business Insights

- West generated the highest completed paid sales, followed by South.
- Technology Copiers, Office Supplies Paper, and Furniture Chairs were the top sub-categories by completed paid sales.
- Standard Class was the most common ship mode.
- Consumer had the highest profit margin among customer segments.
- Refunded, cancelled, and failed order activity appears across all regions and should be monitored separately from completed sales.

## Assumptions and Limitations

- The allowed discount range was assumed to be 0% to 50%.
- Calculation mismatches greater than 1.00 were flagged to allow minor rounding differences.
- Duplicate order IDs with conflicting details were retained and flagged because they require business review.
- Unrecognized dates were not guessed.

## Screenshots Included

### Raw Data Preview
![Raw Data Preview](screenshots/raw_data_preview.png)

### Cleaned Data Preview
![Cleaned Data Preview](screenshots/cleaned_data_preview.png)

### Pivot Summary 1
![Pivot Summary 1](screenshots/pivot_summary_1.png)

### Pivot Summary 2
![Pivot Summary 2](screenshots/pivot_summary_2.png)
