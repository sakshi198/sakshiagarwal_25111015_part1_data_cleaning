# Cleaning Log

## Issues Found

- Total raw records: 932
- Exact duplicate rows found: 20
- Duplicate order IDs found: 12
- Missing region values: 25
- Missing ship mode values: 21
- Missing discounts treated as 0: 18
- Invalid discounts outside the allowed 0% to 50% range: 30
- Missing or unrecognized order/ship dates: 292
- Ship dates earlier than order dates: 75
- Sales calculation mismatches greater than 1.00: 64
- Profit calculation mismatches greater than 1.00: 64
- Cancelled orders: 145
- Failed payments: 69
- Refunded orders: 200

## Cleaning Actions Performed

- Preserved the original workbook as `data/raw_orders.xlsx`.
- Created a separate cleaned workbook as `data/cleaned_orders.xlsx`.
- Standardized text fields by trimming extra spaces, removing unwanted special characters, and normalizing case.
- Standardized similar labels, including payment status, order status, category, segment, and ship mode values.
- Converted valid `order_date` and `ship_date` values into a consistent date format.
- Added `shipping_delay_days`, `cleaned_discount`, `calculated_sales`, `calculated_profit`, `profit_margin`, `order_month`, `order_year`, `data_quality_flag`, and `quality_notes`.
- Removed exact duplicate rows from the cleaned output.
- Retained duplicate `order_id` records and flagged them for review instead of deleting them silently.

## Business Rules Applied

- Missing `region` values were filled as `Unknown` and counted in the quality report.
- Missing `ship_mode` values were filled as `Unknown` and counted in the quality report.
- Missing discounts were treated as 0 only when quantity, unit price, and cost were valid.
- Negative discounts and discounts above 50% were flagged as invalid.
- Cancelled orders were excluded from completed sales summaries.
- Failed payments were excluded from completed sales summaries.
- Refunded orders were summarized separately in the pivot report.
- Ship dates before order dates were flagged as invalid shipping records.
- Sales and profit mismatches greater than 1.00 were flagged for review.

## Assumptions Made

- Discounts greater than 1 were interpreted as percentages and divided by 100 before validation.
- Completed sales summaries include only records where `order_status` is `Completed`, `payment_status` is `Paid`, and the record is not invalid.
- Calculation mismatch tolerance was set at 1.00 to allow minor rounding differences.
- Exact duplicate rows were safe to remove, but duplicate order IDs were kept and flagged.

## Records Removed and Flagged

- Records removed: 20 exact duplicate rows.
- Final records after duplicate removal: 912.
- Clean records: 315.
- Warning records: 205.
- Invalid records: 392.
- Total flagged records: 597.

## Limitations

- Duplicate order IDs require business review because conflicting order details cannot be resolved without source-system confirmation.
- Date values that Excel could not recognize were flagged rather than guessed.
- Invalid discounts were flagged and retained for audit visibility.
- The cleaned workbook is analysis-ready, but invalid records should be excluded or reviewed before financial reporting.
