---
name: revenue-arr
description: Revenue, ARR, annual recurring revenue, total ARR, customer ARR, revenue by region, revenue by country, ARR by segment, biggest customers, top customers by ARR, how much revenue do we have.
---

# Revenue and ARR

## Two ARR definitions
ARR exists in two tables and answers two different questions. Neither is marked canonical in the data, so this guide decides.

| Question | Metric | Formula | Source |
|---|---|---|---|
| How much recurring revenue do we have today? | Customer ARR | `SUM(TOTAL_ARR)` | `PROD.DIM_CUSTOMERS` |
| How much ARR is in deals? | Pipeline ARR | `SUM(ARR)` | `PROD.DIM_OPPORTUNITIES` |

Default: when a user says "ARR", "revenue" or "recurring revenue" with no mention of deals, use Customer ARR.
Use Pipeline ARR only for deals, pipeline, bookings, forecast or won/lost value. See the pipeline guide.
Always name which one you used. Never add the two together.

## Canonical metrics
- **Customer ARR**: `SUM(TOTAL_ARR)` from `DIM_CUSTOMERS`.
- **Customer count**: `COUNT(*)` from `DIM_CUSTOMERS` (1,368). Not `DIM_ACCOUNTS`.
- **Average ARR per customer**: `SUM(TOTAL_ARR) / COUNT(*)` from `DIM_CUSTOMERS`.
- **ARR by region or country**: group `DIM_CUSTOMERS` by `REGION` or `COUNTRY`.

## Grain and join keys
- `DIM_CUSTOMERS`: one row per customer account. Key `ACCOUNT_ID`.
- `DIM_ACCOUNTS`: one row per account. Key `ACCOUNT_ID`. Join to it only for segment, industry, owner.
- Join `DIM_CUSTOMERS` to `DIM_ACCOUNTS` on `ACCOUNT_ID`. This is one to one and safe.

## Anti-patterns
- **Do not join `DIM_CUSTOMERS` to `DIM_OPPORTUNITIES` on `ACCOUNT_ID` and sum `TOTAL_ARR`.** An account can hold several opportunities, so customer rows repeat (1,368 become 1,615) and ARR is inflated. Aggregate opportunities in a CTE first.
- **Do not use `DIM_ACCOUNTS` to count customers.** It holds 20,000 accounts, including prospects. The answer would be fifteen times too high.
- **Do not use `DIM_OPPORTUNITIES.ARR` to report current ARR.** It includes open, lost and nurture deals that are not revenue.

## Example
```sql
SELECT REGION, SUM(TOTAL_ARR) AS customer_arr, COUNT(*) AS customers
FROM B2B_DEMO_DATA.PROD.DIM_CUSTOMERS
GROUP BY REGION
ORDER BY customer_arr DESC;
```
