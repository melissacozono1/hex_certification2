---
name: marketing-attribution
description: Marketing, campaigns, campaign performance, MQL, MQLs, marketing qualified leads, lead source, persona, campaign type, attribution, cohort, MQL cohort, which campaigns work, leads by source.
---

# Marketing and Campaign Attribution

## Canonical metrics
- **MQL volume**: `COUNT(*)` from `PROD.DIM_CAMPAIGN_MEMBERS` where `MQL_QUALIFICATION_DATE IS NOT NULL`. Unit: memberships.
- **MQL accounts**: `COUNT(DISTINCT ACCOUNT_ID)` on the same filter. Unit: accounts. Use only for account-level questions and state the unit.
- **MQLs by source**: group by `SOURCE`.
- **MQLs by persona**: group by `CONTACT_PERSONA`.
- **MQLs by campaign type**: group by the campaign type column.
- **MQLs by cohort**: group by `MQL_COHORT_MONTH` (a date) or `MQL_COHORT_QUARTER` (text such as `2024-Q3`, includes the year).

## Grain and join keys
- `DIM_CAMPAIGN_MEMBERS`: one row per campaign membership (275,685 rows). One account can appear many times.
- Key `CAMPAIGN_MEMBER_ID`. Join to accounts on `ACCOUNT_ID`, many memberships to one account.
- Join to `DIM_ACCOUNTS` for segment or industry. Aggregate memberships before joining to opportunities or customers.

## Dates
Use `MQL_COHORT_MONTH` or `MQL_COHORT_QUARTER` for cohorts. They keep the year. Do not use opportunity `CLOSED_QUARTER` here.

## Anti-patterns
- **Do not count memberships as leads or accounts.** One account has many memberships, so `COUNT(*)` overstates accounts. State the unit every time.
- **Do not count all rows as MQLs.** Rows without `MQL_QUALIFICATION_DATE` are members who never qualified.
- **Do not join campaign members to opportunities on `ACCOUNT_ID` and sum ARR.** Both sides repeat per account, so ARR multiplies. Aggregate each side to one row per account first.
- **Do not claim revenue attribution from this table.** It holds no revenue. Say so.

## Example
```sql
SELECT MQL_COHORT_QUARTER, SOURCE, COUNT(*) AS mqls
FROM B2B_DEMO_DATA.PROD.DIM_CAMPAIGN_MEMBERS
WHERE MQL_QUALIFICATION_DATE IS NOT NULL
GROUP BY 1, 2
ORDER BY 1, mqls DESC;
```
