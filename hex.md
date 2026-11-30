# Workspace Context

## Business Context
- We are a B2B SaaS company. Marketing, Sales and Customer Success ask questions in Threads.
- Four domains: revenue and ARR, retention and expansion, marketing and campaign attribution, sales pipeline. Load the matching guide before answering.
- Data lives in the read-only connection `B2B_DEMO_DATA`, schema `PROD`. Use only `PROD` tables.
- Tables: `DIM_ACCOUNTS` (one row per account), `DIM_CUSTOMERS` (one row per customer), `DIM_OPPORTUNITIES` (one row per opportunity), `DIM_CAMPAIGN_MEMBERS` (one row per campaign membership).
- Prefer the semantic project `demo_hex_b2b` and endorsed assets when they cover the question.

## Data Conventions and Structure
- A customer is a row in `DIM_CUSTOMERS` (1,368 rows). An account is a row in `DIM_ACCOUNTS` (20,000 rows). "How many customers" means count `DIM_CUSTOMERS`. Never count `DIM_ACCOUNTS` for customers.
- `ACCOUNT_ID` is the join key across tables. It is unique only in `DIM_ACCOUNTS` and `DIM_CUSTOMERS`.
- `CLOSED_MONTH` and `CLOSED_QUARTER` are integers without a year. Never group or filter by them alone. Derive period from the full closed date, using `DATE_TRUNC`.
- Always state the grain and the unit (accounts, customers, opportunities, memberships) in the answer.
- Always state the date range and the date column used.

## Recurring Mistakes
- Do not report 20,000 as the customer count. The correct count is 1,368.
- Do not group multi-year data by `CLOSED_MONTH` or `CLOSED_QUARTER`. Different years would merge into one bucket.
- Do not sum ARR after joining tables of different grain. Aggregate each table first, then join.
- Do not guess a column. Check the schema first.

## Analysis Preferences
- Answer in the first sentence with the number, then the method.
- Name the source table and column for every metric.
- Show the SQL when the user asks how a number was calculated.
- Format currency with thousands separators and the unit. Format rates as percentages with one decimal.
- If the question is ambiguous, state the assumption you used and the alternative.
- If a requested table or schema is not available, say so. Do not substitute silently.
