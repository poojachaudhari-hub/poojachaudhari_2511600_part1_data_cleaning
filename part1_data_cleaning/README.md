# Part 1 - Business Data Cleaning Validation and Excel Reporting

## Problem Summary

Clean and validate raw retail order data to create an analysis-ready dataset.

---

## Dataset Description

Retail order dataset containing customer details, orders, discounts, sales and profit.

---

## Tools Used

- Google Sheets
- GitHub

---

## Cleaning Steps

- Removed extra spaces
- Standardized text
- Fixed date formats
- Removed duplicates
- Applied business rules
- Created calculated columns

---

## Business Rules Applied

- Missing Region → Unknown
- Missing Ship Mode → Unknown
- Missing Discount → 0
- Negative Discount → Invalid
- High Discount → Invalid
- Cancelled Orders excluded
- Failed Payments excluded
- Refunded Orders summarized separately

---

## Data Quality Issues Found

- Missing Values
- Duplicate Records
- Invalid Discounts
- Invalid Dates

---

## Pivot Reports

- Sales by Region
- Sales by Category
- Orders by Ship Mode
- Profit Margin by Segment
- Order Status Summary
- Monthly Sales Trend

---

## Key Business Insights

- Highest sales region identified
- Most profitable category identified
- Common shipping mode identified

---

## Assumptions

Missing Discount treated as 0.

Missing Region and Ship Mode treated as Unknown.

---

## Screenshots Included

- Raw Data Preview
- Cleaned Data Preview
- Pivot Summary 2
- Pivot Summary 5