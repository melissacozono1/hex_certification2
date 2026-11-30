---
name: retention-expansion
description: Retention, renewals, renewal date, expansion, upsell, churn, customer success, land date, customers by cohort, customer growth, accounts up for renewal, expansion ARR.
---

# Retention and Expansion

## Canonical metrics
- **Customer count**: `COUNT(*)` from `PROD.DIM_CUSTOMERS` (1,368 rows).
- **Customers landed in a period**: `COUNT(*)` where the land date is in the period.
- **Upcoming renewals**: `COUNT(*)` and `SUM(TOTAL_ARR)` where the renewal date falls in the range.
- **ARR up for renewal**: `SUM(TOTAL_ARR)` on the same filter.
- **Expanded customers**: `COUNT(*)` where the expansion date (`LAST_EXPANSION_DATE`) is not null.
Source for all: `DIM_CUSTOMERS`. ARR here is `TOTAL_ARR`, customer ARR. See the revenue guide.

## Grain and join keys
- `DIM_CUSTOMERS`: one row per customer. Key `ACCOUNT_ID`.
- Join to `DIM_ACCOUNTS` on `ACCOUNT_ID` for segment, industry and owner. One to one, safe.
- Do not join to `DIM_OPPORTUNITIES` for retention metrics. It fans out.

## Dates
- Use the full date columns (land, expansion, renewal). Filter with a date range.
- For month or quarter grouping use `DATE_TRUNC` on the date, so the year is kept.
- The table holds no churn flag. If asked for churn or churn rate, say it is not directly available, and offer renewals due as the closest proxy. Do not invent a churn definition.

## Anti-patterns
- **Do not use `DIM_ACCOUNTS` as the customer base.** It holds 20,000 accounts, most of them not customers. Retention rates would be wrong by an order of magnitude.
- **Do not use `CLOSED_MONTH` or `CLOSED_QUARTER` for cohorts.** They belong to opportunities and carry no year.
- **Do not treat `LAST_EXPANSION_DATE` as expansion amount.** It is a date only. State that dollar expansion is not in this table.

## Example
```sql
SELECT DATE_TRUNC('quarter', RENEWAL_DATE) AS renewal_quarter,
       COUNT(*) AS customers_up_for_renewal,
       SUM(TOTAL_ARR) AS arr_up_for_renewal
FROM B2B_DEMO_DATA.PROD.DIM_CUSTOMERS
WHERE RENEWAL_DATE >= CURRENT_DATE
GROUP BY 1
ORDER BY 1;
```
