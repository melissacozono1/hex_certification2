# A5. Semantic model decision: assessment

Captured 2026-11-30 with Hex CLI 1.2026.11.19, workspace `epam`. Spec used: `docs/hex-semantic-yaml-spec.md`.

## What could and could not be inspected
| Project | Result |
|---|---|
| `demo_hex_b2b` (the project that ships in the workspace) | **Not inspected.** It is not in `hex context semantic-project list`, and `semantic-project get demo_hex_b2b` returned `Forbidden` (trace ID `133fe82d-f02c-42a1-9ca0-675bf78cd5cf`). The `get` call used the SQL id, not a UUID, so retry with the UUID from Context Studio before concluding it is a permission problem. |
| `test-hexpert-melissa` (`01a221cc-8895-7146-9f14-bda51872f6d3`) | Inspected. 4 models, 0 views, on the `[Demo] Hex Public Data` connection, last published 2026-11-28. It is a project in this workspace, not the shipped one. |
| `Test-Conversion-melissa` (`01a1acf8-cdb8-746c-8022-849b1a1d025e`) | Listed only. Different connection (`dbx-epam`), not part of this exercise. |

**The A5 task asks for the shipped project.** Everything below is about `test-hexpert-melissa` and is not evidence about `demo_hex_b2b`. For the exam, inspect `demo_hex_b2b` in the UI and fill the table at the end.

## Assessment of `test-hexpert-melissa` against the four domains
Files pulled with `hex context semantic-project pull` into a scratch folder (not committed).

| Check | Finding |
|---|---|
| Canonical ARR | Defined. `customers.customer_arr` (sum of `total_arr`) is described as canonical customer ARR. The opportunities model has no measure called ARR, only `open_pipeline_arr`, `closed_won_arr`, `closed_won_arr_all_types`, `forecasted_arr`, and its description says it is "not customer ARR". |
| Fan-out join | No direct relation between `customers` and `opportunities`, and the `customers` description says why (1,368 to 1,615). |
| Customers vs accounts | `customers.customer_count` is "the only valid customer count". `accounts` says never to count customers or sum ARR from it. |
| Year-less closed month/quarter | `CLOSED_MONTH` and `CLOSED_QUARTER` are not exposed. Only `closed_date` is, so grouping keeps the year. |
| Stage fields and flags | Flags are described, `is_passed_to_self_serve` is marked overlapping. Stage is exposed as `stage_name` and `stage_numeric`. |
| Win rate and open pipeline | `win_rate` is won over closed. `open_pipeline_arr` uses `NOT is_closed`. |
| MQL unit | `mql_count` (memberships) and `mql_account_count` (accounts) are separate measures. |

## Gaps found
1. **Indirect fan-out path.** `customers` is many-to-one to `accounts`, and `accounts` is one-to-many to `opportunities` and `campaign_members`. A query that mixes a customer measure with an opportunity or campaign dimension may route through `accounts` and repeat customer rows. The missing direct relation does not by itself block this. **Needs a test** with `customer_arr` grouped by an opportunity dimension. I have not run it, and I do not know how Hex resolves multi-hop one-to-many paths.
2. **Retention domain is thin.** Only `expanded_customer_count` exists. There is no renewals-due count or ARR-up-for-renewal measure, and no note that churn is not available. The guide covers these, the model does not.
3. **No total opportunity ARR measure.** There is average, open, won and forecast, but no plain `SUM(arr)`. That is arguably deliberate (it is the ambiguous number), but it is undocumented.
4. **`cm_cohort_quarter`** has no note on whether it includes the year, unlike `mql_cohort_quarter`.
5. **Spec fields.** `func`/`of`, `func_sql`, `filters`, `relations` and `unique: true` look consistent with the spec summary. Fields marked inferred in that summary are not confirmed. Validate against the Hex page before committing.

## Decision (proposed)
**Extend**, do not defend as adequate, because gaps 1 and 2 map to two of the four domains.
- Add to `customers`: `renewals_due_count` (customers with `renewal_date` not null in the queried range) and `arr_up_for_renewal` (sum of `total_arr` on the same filter), with a description that churn is not in the data.
- Add a description to `cm_cohort_quarter` about the year.
- Run the gap 1 test first. If it fans out, make the model block or document the path before endorsing it (A4).

## Extension applied (2026-11-30)
Decision: **extend**. Changes in `semantic_models/` (copied from the pulled `test-hexpert-melissa` files, then edited):
- `customers.yml`: added `renewals_due_count` and `arr_up_for_renewal` (both filter `renewal_date IS NOT NULL`, descriptions require a dated range with the year, and state that churn is not in the data).
- `campaign_members.yml`: `cm_cohort_quarter` now says to group by `cm_cohort_month` for multi-year analysis.
- `hex_context.config.json`: added `semanticProjects` with id `01a221cc-8895-7146-9f14-bda51872f6d3` and path `semantic_models`.

Validation:
- Local check of the spec rules (one base table, a unique dimension, one of `func`/`func_sql`/`func_calc` per measure, relations with `join_sql` and a valid type, unique ids, id format): all four files pass. 6 measures in `customers`, 14 in `opportunities`, 3 in `campaign_members`.
- `hex context preview`: preview `01a22d36-a795-721e-91d1-863db66fee22` created, `test-hexpert-melissa` shown with 4 models, no warnings.
- **Not published.** Publishing would make git the source of the project in Hex. Gap 1 (indirect fan-out) is still untested.

## Evidence still to capture
| Check | Action | Result |
|---|---|---|
| Shipped project inspected | Context Studio, open `demo_hex_b2b`, review models and relations | TODO |
| Fan-out in the shipped project | Run `customer ARR` by an opportunity dimension, compare 1,368 vs 1,615 rows | TODO |
| ARR canonical in the shipped project | Check whether either ARR column is marked canonical | TODO |
| Gap 1 test in `test-hexpert-melissa` | Thread `01a22d39-0dfd-72ac-b3b1-6faa819ce29a` against preview `01a22d36-a795-721e-91d1-863db66fee22`, prompt: `customer_arr` grouped by opportunities `stage_name` | **Gap confirmed.** See below |

## Fan-out test result (2026-11-30)
Run with `hex thread create --preview-id 01a22d36-a795-721e-91d1-863db66fee22 --muted` (about 0.95 credits, model Default Opus 5.5, Governed mode off). Prompt: query `customer_arr` grouped by the opportunities `stage_name` dimension, report rows, sum and the ungrouped total.

| Number | Value |
|---|---|
| Rows returned | 8 (one per stage) |
| Sum of `customer_arr` across the 8 rows | 34,259,957 USD |
| Ungrouped `customer_arr` (1,368 customers) | 30,404,772 USD |
| Difference | +3,855,185 USD, about 12.7% |

The agent reported the path as `customers -> accounts -> opportunities`. So the missing direct relation does **not** block the fan-out: the model routes through `accounts`, which the `customers` description warns about. A customer with opportunities in several stages has its full ARR repeated in each stage.

Caveat: part of this overlap is inherent to grouping a customer measure by a many-valued dimension, and the agent explained it correctly. The gap is that the model allows the query at all and the safeguard described in the `customers` model is bypassed.

## Fix applied and retested (2026-11-30)
Change: removed the `relations` block from `semantic_models/accounts.yml` (the one-to-many relations to `opportunities` and `campaign_members`) and left a comment explaining why. The many-to-one relations from `opportunities`, `campaign_members` and `customers` to `accounts` are unchanged. Local spec check passed. Preview `01a22d3b-a1e9-750c-b722-34feb0fb0522`, 4 models, no warnings.

| Test | Thread | Result |
|---|---|---|
| Same prompt as before: `customer_arr` by opportunities `stage_name` | `01a22d3b-ceea-7488-951c-bbf1b71ed356` (0.34 credits) | **Blocked.** The semantic layer returned "Can't visualize fields from these datasets at the same time: (opportunities)". No grouped result, no inflated sum. Ungrouped `customer_arr` = 30,404,772 USD over 1,368 customers. The agent offered two sound alternatives. |
| Legitimate query still works: `open_pipeline_arr` by `account_segment_type` | `01a22d3b-d84e-774b-b3e9-609754adfba4` (0.24 credits) | **Works.** 11,710,528 USD over 5 segments (SMB 6,269,586; Enterprise 2,203,497; Mid-Market 2,097,729; Strategic 638,897; Other 500,819), path opportunities to accounts. |

Before and after: 34,259,957 USD (+12.7% over the 30,404,772 total) became a refused query. Gap 1 is closed in `test-hexpert-melissa`. This is not evidence about the shipped `demo_hex_b2b`.

Total test cost: about 1.5 credits (three muted threads). The refusal comes from the semantic layer, not from the agent's wording.

Still open: the preview is not published, `demo_hex_b2b` is not inspected, and the project is not endorsed (A4).

## One stage per customer (2026-11-30)
Goal: let Explorers cut customer ARR by stage without fan-out.

Change in `semantic_models/customers.yml`:
- `base_sql_table` became `base_sql_query`: `DIM_CUSTOMERS` left joined to a subquery that keeps one opportunity per `ACCOUNT_ID` (`ROW_NUMBER()` ordered by `STAGE_0_DATE DESC NULLS LAST, OPPORTUNITY_ID`, keep rank 1). The subquery has one row per account, so the join cannot multiply customer rows.
- New dimensions `latest_opportunity_stage_name` and `latest_opportunity_stage_numeric`, with descriptions that say they hold the stage of the most recent opportunity, one value per customer, and that deal-level pipeline by stage belongs to the `opportunities` model.
- No relation between `customers` and `opportunities` was added.
- "Latest" means latest `stage_0_date`, because `created_date` is unreliable in this data (see the `opportunities` model).

Test: preview `01a22d3e-f440-762c-b2b5-8a522cefa3b0`, thread `01a22d3f-0507-711f-89bc-49b8cbc92782` (0.43 credits, muted). Prompt: `customer_arr` grouped by `latest_opportunity_stage_name`.

| Stage | Customer ARR (USD) | Customers |
|---|---|---|
| 0 - Meeting Booked | 163,041 | 6 |
| 1 - Discovery | 77,847 | 5 |
| 2 - Qualified | 46,791 | 4 |
| 3 - Evaluation | 17,128 | 2 |
| 4 - Negotiation | 7,630 | 1 |
| 6 - Nurture | 35,320 | 1 |
| 7 - Closed Lost | 1,423,615 | 81 |
| 8 - Closed Won | 28,633,400 | 1,268 |
| **Total** | **30,404,772** | **1,368** |

The grouped total equals the ungrouped `customer_arr` (30,404,772 USD) and the customer count (1,368). Compare with the earlier fan-out result of 34,259,957 USD. Every customer has a latest opportunity, so there is no empty stage row.

Caveats:
- This is the stage of one opportunity per customer, not of all their deals. It answers "what stage is each customer's latest deal in", which is a design choice to defend in the write-up.
- The result comes from one agent run. The numbers are deterministic (they come from the semantic layer), but the wording will differ.
- Preview only, not published. Previous previews (`01a22d36-...`, `01a22d3b-...`, `01a22d3e-cba3-...`) are superseded.

## Published (2026-11-30)
Preview `01a22d3e-f440-762c-b2b5-8a522cefa3b0` was published with `hex context publish`. The published context now includes `hex.md`, the four guides, `evals.yaml` and the semantic project `test-hexpert-melissa` with the three changes above (renewal measures, `accounts` without one-to-many relations, one stage per customer). Any A8 baseline run without `--preview-id` now measures this state.
