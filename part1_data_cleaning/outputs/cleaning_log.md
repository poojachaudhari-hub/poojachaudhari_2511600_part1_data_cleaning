# Cleaning Log

## Issues Found

- Extra spaces in text fields
- Mixed upper/lower case values
- Missing values in Region
- Missing values in Ship Mode
- Missing Discount values
- Invalid Discounts
- Duplicate records
- Invalid Shipping Dates

---

## Cleaning Actions Performed

- Trimmed extra spaces
- Standardized text formatting
- Converted dates into consistent format
- Filled missing Region with "Unknown"
- Filled missing Ship Mode with "Unknown"
- Filled missing Discount with 0
- Calculated Shipping Delay Days
- Removed exact duplicates
- Flagged conflicting duplicate Order IDs

---

## Business Rules Applied

- Negative Discount marked Invalid
- Discount above allowed range flagged
- Cancelled Orders excluded from completed sales summary
- Failed Payments excluded from completed sales summary
- Refunded Orders summarized separately
- Invalid Shipping Dates flagged

---

## Assumptions

- Missing Discount assumed as 0
- Unknown Region used where Region was blank
- Unknown Ship Mode used where Ship Mode was blank

---

## Records Removed

(Write actual number)

Example

15 Exact Duplicate Rows Removed

---

## Records Flagged

(Write actual number)

Example

8 Records Flagged for Review

---

## Limitations

- Business rules applied based on assignment instructions.
- Source data was assumed correct where no validation rule was provided.