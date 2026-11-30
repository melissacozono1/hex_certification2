---
name: pipeline-funnel
description: Sales pipeline, open pipeline, funnel, win rate, closed won, closed lost, deals, opportunities, forecast, loss reason, stage, pipeline by stage, pipeline by owner, quarterly bookings.
---

# Sales Pipeline and Funnel

## Canonical metrics
- **Opportunity count**: `COUNT(*)` from `DIM_OPPORTUNITIES`.
- **Open pipeline ARR**: `SUM(ARR)` where `IS_CLOSED = FALSE`.
- **Won ARR**: `SUM(ARR)` where `IS_WON = TRUE`.
- **Win rate**: `COUNT_IF(IS_WON) / COUNT_IF(IS_CLOSED)`. Denominator is closed deals only.
- **Loss reasons**: count by `LOSS_REASON` where `IS_CLOSED = TRUE AND IS_WON = FALSE`.
All come from `PROD.DIM_OPPORTUNITIES`. Pipeline ARR is `DIM_OPPORTUNITIES.ARR`. It is not customer ARR. See the revenue guide.

## Stage and flags
Stage exists three ways. Pick one and say which.
- `STAGE_NAME`: label for display and grouping.
- `STAGE_NUMERIC`: order for sorting and "past stage N" filters.
- `FORECAST_CATEGORY`: forecast roll-ups only.
Flags are booleans, not stages. Use only these meanings:
- `IS_CLOSED`: deal ended, won or lost.
- `IS_WON`: closed won. Always combine with `IS_CLOSED` for rates.
- `IS_UP_FUNNEL`, `IS_DOWN_FUNNEL`, `IS_NURTURE`, `IS_PASSED_TO_SELF_SERVE`: overlapping, undocumented. Do not use them for headline numbers. If a user asks, state they are undocumented and ask what they mean.

## Grain and join keys
- `DIM_OPPORTUNITIES`: one row per opportunity. An account can hold several.
- Join key to accounts and customers: `ACCOUNT_ID`. It is many opportunities to one account.

## Dates
`CLOSED_MONTH` and `CLOSED_QUARTER` have no year. For a quarter, filter on the closed date range or use `DATE_TRUNC('quarter', <closed date>)`. Never `CLOSED_QUARTER = 3` alone.

## Anti-patterns
- **Do not join `DIM_CUSTOMERS` to `DIM_OPPORTUNITIES` on `ACCOUNT_ID` before aggregating.** It fans out: 1,368 customers return 1,615 rows and ARR is inflated. Pre-aggregate opportunities per `ACCOUNT_ID` in a CTE, then join.
- **Do not compute win rate over all rows.** Open deals are not losses. Use closed deals as the denominator.
- **Do not group by `CLOSED_QUARTER` across years.** Q3 of different years merges.

## Example
```sql
WITH opp AS (
  SELECT ACCOUNT_ID, SUM(ARR) AS pipeline_arr
  FROM B2B_DEMO_DATA.PROD.DIM_OPPORTUNITIES
  WHERE IS_CLOSED = FALSE
  GROUP BY ACCOUNT_ID
)
SELECT c.REGION, SUM(opp.pipeline_arr) AS open_pipeline_arr
FROM B2B_DEMO_DATA.PROD.DIM_CUSTOMERS c
JOIN opp ON opp.ACCOUNT_ID = c.ACCOUNT_ID
GROUP BY c.REGION;
```
