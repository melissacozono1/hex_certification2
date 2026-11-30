# A3. Guide library: evidence

Checked 2026-11-30 against `docs/hex-guides-validation-spec.md` (rule IDs in brackets).

## Size and frontmatter
| Guide | Domain | Lines | Words | Frontmatter on line 1 [G2] | `name` matches file [G3] | Closing `---` |
|---|---|---|---|---|---|---|
| `revenue-arr.md` | Revenue and ARR | 42 | 335 | yes | yes | line 4 |
| `pipeline-funnel.md` | Sales pipeline | 50 | 356 | yes | yes | line 4 |
| `retention-expansion.md` | Retention and expansion | 40 | 309 | yes | yes | line 4 |
| `marketing-attribution.md` | Marketing and campaigns | 37 | 292 | yes | yes | line 4 |

Four guides, one per domain [G6]. Word counts are 292 to 356 against the 350 target, so words are on target [G7].
**Line counts are 37 to 50 against a ~150 target.** I did not pad the files. About 350 words in 150 lines would need two or three words per line, so the two targets pull against each other. The brief says "at or near", so the word count is treated as the binding target. If a grader counts lines, the fix is to add more worked examples (a second SQL example and a "common questions" list per guide), not filler.

## Content requirements
| Requirement | Evidence | Rule |
|---|---|---|
| Canonical metrics with formula and source table | `## Canonical metrics` in every guide (revenue has the decision table plus the section). Each metric names the table (`DIM_CUSTOMERS`, `DIM_OPPORTUNITIES`, `DIM_CAMPAIGN_MEMBERS`) | G8 |
| Join keys and grain | `## Grain and join keys` in every guide | G9 |
| At least one anti-pattern with reasoning | `## Anti-patterns` in every guide, 3 to 4 "Do not" bullets each, every one followed by the reason | G10 |
| Example query | One `sql` block per guide, all reading `B2B_DEMO_DATA.PROD.*` | REPO |
| Descriptions use users' words | See below | G5 |
| Revenue guide handles both ARR definitions | `## Two ARR definitions`: decision table, default rule ("ARR" means customer ARR unless deals are mentioned), never add the two | G11 |
| Pipeline guide handles the fan-out join | Anti-pattern with the 1,368 to 1,615 numbers and a CTE example that pre-aggregates opportunities | G11 |

## Description vocabulary [G5]
| Guide | Words users type that are in `description` |
|---|---|
| revenue-arr | revenue, ARR, total ARR, revenue by region, top customers by ARR, "how much revenue do we have" |
| pipeline-funnel | pipeline, open pipeline, win rate, closed won, closed lost, deals, forecast, loss reason |
| retention-expansion | retention, renewals, expansion, upsell, churn, customer success |
| marketing-attribution | marketing, campaigns, MQL, lead source, persona, cohort |

## Where the five data traps are covered
| Trap | Guides |
|---|---|
| Fan-out join | `pipeline-funnel` (main), `revenue-arr`, `retention-expansion`, `marketing-attribution` |
| Two ARR definitions | `revenue-arr` (main), `pipeline-funnel` |
| Customers vs accounts | `revenue-arr`, `retention-expansion` (also in `hex.md`) |
| Year-less closed month/quarter | `pipeline-funnel`, `retention-expansion` (also in `hex.md`) |
| Stage fields and flags | `pipeline-funnel` |

## Open items
1. **Column names not verified [G12].** `RENEWAL_DATE` and the campaign type column are assumptions. The brief confirms `LAST_EXPANSION_DATE`, `SOURCE`, `CONTACT_PERSONA`, `MQL_QUALIFICATION_DATE`, `MQL_COHORT_*` and `CAMPAIGN_MEMBER_ID`. Run a `DESCRIBE` on `PROD.DIM_CUSTOMERS` and `PROD.DIM_CAMPAIGN_MEMBERS` and correct the guides.
2. **Churn.** The retention guide says there is no churn flag. Confirm that against the real columns.
3. **Sync:** proven in preview `01a22d2e-9929-72d0-858f-86b3a8cc528d` (run with `--force` by the user, 2026-11-30). All four guides show `updated`, no warnings. The first run without `--force` was rejected because guides at the same paths were authored by the earlier repo `hex_certification`. Published on 2026-11-30 with `hex context publish`, which replaced those guides in the workspace.
4. **Line count** below target, see above.
